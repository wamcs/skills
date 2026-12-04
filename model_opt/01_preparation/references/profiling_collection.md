# Profiling 采集

## 目录

- [三种性能测量及其覆盖范围](#三种性能测量及其覆盖范围)——wall-clock / L0 / L1
- [采集规则](#采集规则) / [wall-clock benchmark 模板](#wall-clock-benchmark-模板) / [L0 / L1 采集模板](#l0--l1-采集模板)
- [训练场景适配](#训练场景适配)（含 Lightning/Trainer/DeepSpeed 接入）/ [多卡并行推理采集](#多卡并行推理采集切分模型回归-phase-1-时) / [GPU 对比采集](#gpu-对比采集)
- [采集前检查](#采集前检查)

## 三种性能测量及其覆盖范围

优化过程中有三种性能测量，它们的采集方式不同但**必须覆盖完全相同的代码范围**——即模型的全部功能代码（包括安全检查器、后处理器等辅助组件，禁止禁用任何功能组件）：

| 测量 | 定义 | 采集方式 | 用途 |
|------|------|---------|------|
| **wall-clock** | 无 profiler 的真实端到端时间 | `torch.npu.synchronize()` → 计时 → `synchronize()` → 计时，取 ≥20 次中位数 | 真实性能基准；下界分析|
| **L0** | 仅 NPU 活动的 profiling，不注入 CPU barrier | `torch_npu.profiler.profile(activities=[NPU])` + `tensorboard_trace_handler` | 下界分析；L0/L1 交叉验证 |
| **L1** | CPU + NPU + 调用栈 + 内存 + AI Core 指标的 profiling | `torch_npu.profiler.profile(activities=[CPU,NPU], with_stack=True, ...)` + `tensorboard_trace_handler` | 瓶颈分析主力；交给 `run_analysis.py` |

**覆盖范围一致**：三者的"被测代码段"必须完全相同。例如若 wall-clock 框了 `input.to(device) + model(input)`，则 L0/L1 的 `with profiler.profile(...)` 块内也必须是 `input.to(device) + model(input)`。

## 采集规则

1. **环境变量**：必须在 `import torch_npu` 前设置 `TASK_QUEUE_ENABLE=2`（异步流水）和 `CPU_AFFINITY_CONF=1`（CPU 绑核）；完整性能环境变量清单（LD_PRELOAD、内存池策略、多卡 HCCL 等）见 [00 环境参考](../../00_adaptation/references/environment_reference.md)
2. **输出路径**：`<workspace>/profiling/<YYYYMMDD_HHMMSS>/`，禁止 `/tmp` 或无时间戳路径；每次更新 `profiling/latest` 软链接
3. **禁止 `export_chrome_trace`**：只产出 trace.json，不产出 `step_trace_time.csv`，无法做 L0/L1 交叉验证和下界分析。必须用 `tensorboard_trace_handler`
4. **采集与业务分离**：业务推理逻辑封装为函数（ `run_inference(model, input_data)`），采集脚本只包围这个函数。优化改函数内部，采集脚本不改
5. **warmup**：推理场景采集前手动预热 3 次（触发编译/缓存），不使用 schedule；训练场景用 `schedule(skip_first=20)` 替代
6. **输入数据**：L1 采集使用 Phase 1 选定的 1 条生产主流 regime 代表样本（见 [SKILL.md](../SKILL.md) 第一节）；wall-clock 和 L0 在性能数据（全部 regime 代表）上采集，同一条输入重复 ≥20 次取中位数。下方模板中的 `input_data` 对应当前测量的输入

## wall-clock benchmark 模板

```python
import time, torch_npu

# warmup
for _ in range(3):
    run_inference(model, input_data)
torch.npu.synchronize()

# benchmark（计时范围 = run_inference 的代码范围，须与 L0/L1 一致）
times = []
for _ in range(20):
    torch.npu.synchronize()
    t0 = time.perf_counter()
    run_inference(model, input_data)
    torch.npu.synchronize()
    t1 = time.perf_counter()
    times.append((t1 - t0) * 1000)  # ms

times.sort()
print(f"median={times[len(times)//2]:.2f}ms  p10={times[len(times)//10]:.2f}ms  p90={times[len(times)*9//10]:.2f}ms")
```

## L0 / L1 采集模板

L0 和 L1 的唯一区别是 profiler 参数——L0 仅 NPU 活动，L1 增加 CPU + 调用栈 + 内存 + AI Core 指标。共用路径构造和 warmup：

```python
import os, datetime, torch, torch_npu

# --- 路径构造（L0/L1 共用）---
PROFILING_BASE = os.path.join(os.getcwd(), "profiling")
timestamp = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
profiling_dir = os.path.join(PROFILING_BASE, timestamp)
os.makedirs(profiling_dir, exist_ok=True)
latest = os.path.join(PROFILING_BASE, "latest")
if os.path.islink(latest): os.remove(latest)
os.symlink(timestamp, latest)

# --- warmup（L0/L1 共用）---
for _ in range(3):
    run_inference(model, input_data)
torch.npu.synchronize()

# --- L0 采集 ---
with torch_npu.profiler.profile(
    activities=[torch_npu.profiler.ProfilerActivity.NPU],
    on_trace_ready=torch_npu.profiler.tensorboard_trace_handler(profiling_dir)
) as prof:
    run_inference(model, input_data)  # ← 与 wall-clock 同一函数，覆盖范围一致
    prof.step()

# --- L1 采集（替换上方 with 块）---
# with torch_npu.profiler.profile(
#     activities=[torch_npu.profiler.ProfilerActivity.CPU,
#                 torch_npu.profiler.ProfilerActivity.NPU],
#     with_stack=True, record_shapes=True, profile_memory=True,
#     experimental_config=torch_npu.profiler._ExperimentalConfig(
#         profiler_level=torch_npu.profiler.ProfilerLevel.Level1,
#         aic_metrics=torch_npu.profiler.AiCMetrics.PipeUtilization),
#     on_trace_ready=torch_npu.profiler.tensorboard_trace_handler(profiling_dir)
# ) as prof:
#     run_inference(model, input_data)
#     prof.step()
```

**L0 目录路径需记录**：`run_analysis.py --l0-dir <此目录>` 会用此数据与 L1 做交叉验证和下界分析。第 0 轮用 Phase 1 基线 L0；第 i 轮用第 i-1 轮 Phase 4 的 L0。

**L1 采集后**：将 L1 目录传给 `run_analysis.py <l1_dir> --l0-dir <l0_dir>` 即可进入 Phase 2 分析。L1 的 `with_stack=True` 和 `profile_memory=True` 会显著增大输出（可达数 GB），确认磁盘空间充足。

## 训练场景适配

训练与推理的差异仅在两点：用 `schedule(skip_first=20)` 替代手动 warmup，用 `for step, batch in enumerate(dataloader)` 替代单次调用。profiler 参数同上。

```python
with torch_npu.profiler.profile(
    activities=[...],  # L0: [NPU]；L1: [CPU, NPU] + with_stack 等
    schedule=torch_npu.profiler.schedule(wait=1, warmup=1, active=1, repeat=1, skip_first=20),
    on_trace_ready=torch_npu.profiler.tensorboard_trace_handler(profiling_dir)
) as prof:
    for step, batch in enumerate(dataloader):
        train_step(batch)
        prof.step()
```

### 训练框架接入

三种框架的差异仅在 profiler 的启停接入点（哪个回调），profiler 参数构造完全一致：

- **PyTorch Lightning**：`on_train_start` 启动 profiler，`on_train_batch_end` 调 `prof.step()`，`on_train_end` 停止
- **HuggingFace Trainer**：`on_train_begin` 启动，`on_step_end` 调 `prof.step()`，`on_train_end` 停止
- **DeepSpeed 多卡**：每张卡独立采集，写入 `rank_<n>/` 子目录（`run_analysis.py --rank N` 定位）。只要涉及通信瓶颈分析就必须全卡采集

## 多卡并行推理采集（切分模型回归 Phase 1 时）

多卡切分模型（[07_parallel_splitting](../../07_parallel_splitting/SKILL.md) 验证通过后回归主线）**完全按上述主流程采集**，唯一的区别是采集脚本以多进程方式启动，带来两个必然后果：

- **启动**：`python script.py` → `torchrun --nproc_per_node=N script.py`
- **输出路径**：N 个进程执行同一脚本，输出目录须按 rank 区分——`profiling/<timestamp>/rank_<n>/`（profiler 参数与路径规范本身不变）
- **wall-clock**：各 rank 独立计时，端到端时间取 max（最慢 rank 决定整体）

推荐直接覆写 Phase 1 单卡脚本（保留 git 历史），切分接入的 `disable_parallel()` 可还原单卡行为。多卡目录无需特殊处理——`run_analysis.py` 自动检测 `rank_N` 子目录进入跨 Rank 对比（通信数据需 L1 采集，L0 无 communication.json）。

## GPU 对比采集

跨平台对比时，GPU 侧用 `torch.profiler`（而非 `torch_npu.profiler`）+ `ProfilerActivity.CUDA`（而非 `.NPU`），不使用 `experimental_config`。务必与 NPU 侧 L0 配对：相同输入数据、相同代码范围。

## 采集前检查

- 业务脚本可在不采集的情况下稳定跑通
- 已设置 `TASK_QUEUE_ENABLE=2` 和 `CPU_AFFINITY_CONF=1`
- 运行了 `scripts/validate_profiling_env.py` 确认环境就绪
- warmup 已完成（推理 ≥3 次，训练 `skip_first=20`）
- 磁盘空间充足（L1 可达数 GB）
- L0 目录路径已记录（供下一轮 Phase 2 交叉验证）
