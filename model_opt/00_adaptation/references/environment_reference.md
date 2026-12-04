# CANN 环境配置参考

> Phase 0 模型适配与 profiling 采集的次级参考：诊断命令、torch_npu 验证代码、环境变量清单、版本配套确认、常见报错。

## 目录

- [1. 环境诊断命令](#1-环境诊断命令)
- [2. torch_npu 验证代码片段](#2-torch_npu-验证代码片段)
- [3. 环境变量配置清单](#3-环境变量配置清单)——基础 / 性能 / Python 级
- [4. 版本配套确认方法](#4-版本配套确认方法)
- [5. 常见报错及解决方案](#5-常见报错及解决方案)

## 1. 环境诊断命令

```bash
# 确认芯片型号、驱动版本、卡数、运行状态
npu-smi info

# 查看具体卡的健康状态
npu-smi info -t health -i 0

# 确认 CANN 工具链版本
cat $ASCEND_HOME_PATH/version.cfg
# 或：
cat ~/Ascend/ascend-toolkit/latest/version.cfg

# 确认 OPP 算子包
ls $ASCEND_HOME_PATH/opp/built-in/op_impl/

# 激活工具链（每次新 shell 后需执行）
source ~/Ascend/ascend-toolkit/latest/set_env.sh
```

## 2. torch_npu 验证代码片段

```python
import torch
import torch_npu

# 检查设备可见性
print("NPU 卡数:", torch.npu.device_count())
print("torch_npu 版本:", torch_npu.__version__)

# 简单功能验证
tensor = torch.ones(3, 3).npu()
print("设备:", tensor.device)   # 应输出 npu:0
print("加法测试:", (tensor + tensor).sum().item())  # 应输出 18.0

# torchair 版本
import torchair
print("torchair 版本:", torchair.__version__)
```

## 3. 环境变量配置清单

### 基础环境变量

| 变量名 | 作用 | 示例值 |
|---|---|---|
| `ASCEND_RT_VISIBLE_DEVICES` | 控制可见 NPU 卡 | `0,1,2,3` |
| `ASCEND_GLOBAL_LOG_LEVEL` | 日志级别 (0=Debug,1=Info,3=Error) | `3` |
| `ASCEND_SLOG_PRINT_TO_STDOUT` | 日志输出到控制台 | `0` |
| `ASCEND_HOME_PATH` | CANN 工具链安装目录 | `~/Ascend/ascend-toolkit/latest` |
| `LD_LIBRARY_PATH` | 动态库搜索路径（set_env.sh 自动设置） | -- |

### 性能环境变量

以下变量通过 `export` 设置（在启动 Python 前），用于优化 NPU 推理性能。

| 变量名 | 作用 | 示例值 | 说明 |
|---|---|---|---|
| `TASK_QUEUE_ENABLE` | Host-Device 异步流水 | `2` | 消除逐算子同步等待 |
| `CPU_AFFINITY_CONF` | CPU 绑核 | `1` | 减少调度抖动，使采集数据稳定可复现 |
| `LD_PRELOAD` | 高性能 malloc | `libjemalloc.so` 或 `libtcmalloc.so` | 减少 Python 内存分配开销（`empty_tensor` 高频场景显著） |
| `PYTORCH_NPU_ALLOC_CONF` | NPU 内存池策略 | `expandable_segments:True` | 减少 NPU 内存碎片，降低 allocator 同步阻塞 |
| `HCCL_BUFFSIZE` | 通信缓冲区大小（MB） | `32` | 多卡场景优化，单卡推理不需要 |
| `HCCL_CONNECT_TIMEOUT` | HCCL 跨节点连接超时（秒） | `600` | 多卡**跨节点**防连接超时，单机不需要 |
| `MULTI_STREAM_MEMORY_REUSE` | 多流内存复用 | `1` | 通信流内存提前释放给计算流复用，多流重叠场景建议开启 |

> `TASK_QUEUE_ENABLE=2` 不开启则每个 kernel 都要等 host 确认，profiling 中表现为 wait time 均匀分布在所有 kernel 上。
> `LD_PRELOAD` 优先用 `libtcmalloc.so`，若系统未安装可用 CANN 自带的 `libjemalloc.so`（路径如 `~/Ascend_local/cann-8.5.0/aarch64-linux/lib64/libjemalloc.so`）。


## 4. 版本配套确认方法

```bash
# PyTorch 版本
python3 -c "import torch; print(torch.__version__)"

# torch_npu 应与 PyTorch 主版本匹配
# 例：PyTorch 2.1.0 -> torch_npu 2.1.0.postX
python3 -c "import torch_npu; print(torch_npu.__version__)"

# 查询官方配套表
# https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/80RC3alpha001/softwareinstall/instg/instg_0019.html
```

## 5. 常见报错及解决方案

### libhccl.so 缺失
```
OSError: libhccl.so: cannot open shared object file
```
**解决**：`set_env.sh` 未执行，或 CANN 工具链未安装。
```bash
source ~/Ascend/ascend-toolkit/latest/set_env.sh
ldconfig -p | grep hccl  # 验证库可见
```

### 错误码 EI0006 / 561103
```
[ERROR] RUNTIME(561103) 设备初始化失败
```
**解决**：多见于 `ASCEND_RT_VISIBLE_DEVICES` 设置与实际卡号不匹配，或驱动版本与 CANN 不配套。
```bash
npu-smi info  # 确认实际卡 ID
export ASCEND_RT_VISIBLE_DEVICES=0  # 从逻辑 0 开始
```

### torch_npu 导入后 npu 设备不可见
```python
import torch_npu
print(torch.npu.is_available())  # 输出 False
```
**解决**：检查 `npu-smi info` 是否正常，确认 `ASCEND_RT_VISIBLE_DEVICES` 已设置，确认 `set_env.sh` 已执行。

