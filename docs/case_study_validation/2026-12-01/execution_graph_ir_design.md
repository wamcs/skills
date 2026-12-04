# 02_bottleneck_analysis 改造方案：计算图骨架 + Profiling 标注

> 状态：v1.0（整体重写，取代 v0.1-v0.3 系列讨论稿；多实例校验结论已吸收进正文与附录 A）
> 定位：讨论稿。方法论自洽优先；本目录的案例分析报告（HTML）仅是灵感来源之一，**不作为规范来源**
> 输入边界：profiling 产物（Phase 1 采集）+ 计算图捕获（FX / dispatch / GE）+ 源码。**不使用 evidence_db**——它是 Phase 5 的产物，本阶段不存在
> 目标读者：本仓库维护者 + 实施 agent

## 1. 目标与边界

### 1.1 现状问题

- 8 个 parse 脚本把 CANN profiling 各自解析成 markdown 文本，`run_analysis.py` 用正则从文本里抠信号行——信号无结构，下游只能做文本处理
- 根因定位（信号→源码→归因→收益排序→candidates.md）全靠 agent 手工推理，判定质量无法回归验证
- 算子耗时、数据流依赖、内存变化散落在不同 profiling 文件里，没有一个统一的查询面

### 1.2 目标

1. 统一数据结构：**计算图为骨架、profiling 为标注**的一张图
2. 根因定位 = 图上的**偏差计算**（期望 vs 观测），规则可单测、可在历史工作区上回归
3. 候选携带证据子图，03 的方案设计从"读报告文字"变为"查图上的相关投影"

**非目标**：方案全自动生成（fix_family 提示为止）；全局联合优化求解（交互效应靠 A/B 实测）；改动 01/04 模块；覆盖"意图违背"类深层语义理解（只做数量级预警）。

### 1.3 输入边界

运行时输入三样：**profiling 产物**（Phase 1 采集的 CSV/db/trace_view）、**计算图捕获**（FX / dispatch / GE，一次额外采集步骤）、**源码**（静态审计与检索）。不使用 evidence_db。

## 2. 核心架构：计算图为骨架，profiling 为标注

### 2.1 一句话

**骨架来自计算图捕获（torch 层 FX + 执行序列 dispatch + 设备层 GE 视图），profiling 数据作为标注落在图节点上；根因 = 期望与观测在图上的偏差；具体子问题只看相关投影。**

### 2.2 为什么以计算图为核心（而不是用 profiling 重建图）

| profiling 重建方案的难题 | 计算图骨架方案 |
|---|---|
| tensor 级 dataflow 依赖不可直接观测，只能 shape 匹配推断 | **dataflow 是图的原生边**（FX/GE 的有向边），不用推断 |
| 算子→源码定位依赖 Call Stack（可断） | **module stack 与源码引用是 FX 捕获的原生属性** |
| 循环/迭代结构靠计数反推 | 捕获图 + 实例重复计数，结构天然在 |
| 观测与结构混在一起，难以做"期望 vs 观测" | 结构（图）与观测（标注）分离，偏差计算有了两边的锚 |

代价与兜底：捕获需要额外跑一次模型（透传 backend，逐位一致）；dynamo 捕获不了的区域（ScriptModule、强动态控制流）由 **dispatch 模式兜底**——TorchDispatchMode 逐算子记录真实执行序列，对任何可运行模型恒成立（SE3 实证）。捕获工具已成熟：`dump_tool`（独立 git 仓库，模型无关/设备无关/不要求可图编译，17+ 模型产物）。

### 2.3 三层骨架与分工（FX 与 GE 负责的部分不同）

| 层 | 来源 | 提供什么 | 适合的子问题 |
|---|---|---|---|
| **torch/FX 层** | dynamo 捕获（透传 backend） | 算子逻辑结构、模块层级（module stack）、源码引用、torch 级数据流 | 融合候选（QKV 合并）、模块级精度、结构重排、冗余消除 |
| **aten/dispatch 层** | TorchDispatchMode 运行时记录 | **真实执行序列**（eager 真理）、每算子真实 shape/dtype、图断裂区兜底 | 执行对账、迭代结构、断桥区分析 |
| **设备/GE 层** | GE 图导出（`export_ge_graph`）+ profiling kernel | NPU 算子形态（aclnn 级）、format/layout、执行单元（AI Core/AIV/AI_CPU）、tiling | 布局转换、AI_CPU 回退、融合算子 shape 效率 |

捕获链兜底顺序：dynamo FX（结构最优）→ 断裂区回退 dispatch 段 → dynamo 不可达处（ScriptModule 等）由 dispatch 全覆盖；GE 视图按需导出。三层之间有**分解关系**（FX 算子 → aot core-aten 分解 → GE/设备算子），构成纵向边。

### 2.4 profiling 落图：补充什么

profiling 不是骨架，而是给骨架补充"实际发生了什么"——算子耗时、执行计数、真实形状、内存变化，并**补全/校验 dataflow**（捕获图是结构性的；运行时实际走了哪条分支、哪个张量真的被复用了，由 dispatch 序列与 memory 记录确认）：

| 标注 | 来源 | 落点 |
|---|---|---|
| 算子耗时 | op_statistic / kernel_details（Tier 3 采集直接查 db TASK） | cluster 槽（§2.5） |
| 执行计数 | 同上 | cluster 槽（count = 观测到的"每迭代 × 步数 × 层数"） |
| 真实 shape / dtype | kernel_details / db COMPUTE_TASK_INFO（含 Input 与 **Output** Shapes） | cluster 槽（与捕获 shape 对照，差异即线索） |
| 内存变化 | memory_record（alloc/free 事件） | tensor 边的生命周期区间；alloc 事件归属到图节点 |
| 同步 / 流 | trace_view / db CANN_API（SynchronizeStream 等）+ kernel 流号 | 执行时序投影（§6） |
| host 耗时 | operator_details / api_statistic | aten 层节点 |

### 2.5 对齐机制：cluster 槽

图节点与 profiling 观测的对齐单位是 **cluster =（图节点, shape 签名, 执行上下文）**：

- 同一 FX/GE 节点在循环中执行 N 次 → 一个 cluster：count=N、时间分布、shape 分布为标注
- 对齐手段：dispatch 捕获序列 ↔ profiling 的算子序列按（算子名, shape, 次序）匹配；**置信度分级**——同 run 对齐 exact，跨 run 结构对齐 inferred
- 规模问题由 cluster 塌缩解决（实测 55 万次 kernel 调用塌缩为个位数 cluster）

### 2.6 子问题投影

分析具体子问题时**只观察相关的层、边类型与标注子集**——投影是过滤器，不是物化的图：

| 子问题 | 投影（层 × 边 × 标注） |
|---|---|
| 算子融合 | FX 链 + 耗时标注 + dispatch 计数 |
| 布局/格式 | GE 层 + format 标注 + trans 边耗时 |
| 同步/流水 | 执行时序 + 同步事件 + 关键路径 |
| 精度 | dtype 标注 + 迭代环 + 模块层级 |
| 冗余/死代码 | dataflow 可达性 + 计数 |
| 内存 | tensor 生命周期 + alloc 事件 |

### 2.7 语义信息的引入：分阶段

- **阶段 1（推荐起点）**：**不**定义新的 Line A 信息结构。语义随 FX 捕获免费获得（module stack、源码引用、torch 级 dataflow）；核心改造 Line B，Line A 现状不动，合并仍由 agent 完成（拿图的事实 + Line A 的叙述对账）
- **阶段 2（可选增强）**：Line A 输出结构化"期望"（循环不变量、预期调用数、设计意图）作为图上的 `expectation` 标注，激活计数对账类偏差计算。schema 预留槽位，增强是叠加不是重构——做不做、何时做由阶段 1 的实战效果决定

## 3. 图 Schema

### 3.1 节点（按层）

| 层 | 节点类型 | 关键属性 |
|---|---|---|
| torch/FX | `FxOp` | 算子类型、输入输出 spec、module stack、源码引用 |
| torch/FX | `Scope` | 模块路径（层级树，语义归属轴） |
| aten | `AtenOp` | dispatch 记录的算子 + 真实 shape/dtype |
| 设备 | `DeviceOp` | NPU 算子（aclnn/GE）、core_type、format、block_dim、mte/mac 拆分 |
| 执行 | `SyncPoint` | 同步类型（.item/.cpu/SynchronizeStream）、源码引用 |
| 执行 | `AllocEvent` | size、生命周期区间 |
| 执行 | `CommOp` | 通信原语、size、带宽（多卡时启用） |
| 执行 | `Step` / `Segment` | 迭代步（时间窗推导）；采集分段（regime，来自采集目录结构） |

### 3.2 边

| 边 | 含义 | 来源 | 置信度 |
|---|---|---|---|
| `dataflow` | 生产者 → 消费者 | **图原生**（FX/GE 有向边）；运行时实际边由 dispatch 序列补全/确认 | exact |
| `decompose` | FxOp → AtenOp → DeviceOp 的纵向分解 | aot 捕获 / dispatch 记录 | exact |
| `execute` | AtenOp ↔ DeviceOp 执行对应 | db `CANN_API.connectionId ↔ TASK.connectionId` 数值 join（Tier 3）；低档采集回退时间序启发 | exact / inferred |
| `stream_order` | 同流 kernel 时序 | kernel 时间戳 + 流号 | exact |
| `sync` | 同步点 ↔ 执行段 | 同步语义提取 | exact |
| `lifecycle` | AllocEvent ↔ tensor 边 | memory_record 对齐 | exact |
| `phase_of` | 节点 → Step → Segment | step_trace 时间窗 | exact |
| `expectation` | Scope → cluster 的期望标注 | Line A 阶段 2（可选） | declared |

### 3.3 标注槽（cluster）

`cluster = (图节点, shape 签名, 执行上下文)`，携带：count、时间分布（total/avg/max）、真实 shape 分布、内存区间、所在流、迭代周期（实例序列的重复性检测）。

### 3.4 三条纪律

1. **溯源**：每个节点/边/标注可回溯到原始来源（CSV 行号 / db 表主键 / 捕获文件）
2. **置信度传播**：规则产出的候选置信度 = 所用边与标注的最低置信度；inferred 级候选进 agent 复核通道
3. **断桥降级**：桥缺失时按规则契约声明的路径降级；兜底三件套（shape 指纹、时间线相邻性、源码检索）为一等桥参与置信度体系

## 4. 构建流程

### 4.1 步骤

```
1. 捕获   dump_tool 跑 dynamo FX + dispatch（GE 视图按需）→ 三层骨架
2. 组装   骨架分层落图；按 Segment 分片；采集配置归一化（段名 → (regime, L0/L1)）
3. 落标注 profiling 按 §2.4 落图；cluster 塌缩；数据完备度分档决定来源与置信度
4. 体检   桥健康报告（§4.3）+ 锚一致校验（op_statistic / api_statistic rollup 对账）
5. 结构   迭代环检测（实例序列周期性 + 可选 Line A loop_info）
```

### 4.2 profiling 数据完备度四档（决定 execute 边与标注来源）

| 档 | 采集形态（12 模型实测） | execute 边来源 | shapes 来源 |
|---|---|---|---|
| Tier 3 | 全量 db（TASK/CANN_API/COMPUTE_TASK_INFO） | connectionId join（实测 97%+ 精确） | db 或 CSV |
| Tier 2 | CSV + host-only db（PYTORCH_API 等） | trace_view flow / 时间启发 | CSV（L1 段） |
| Tier 1 | CSV 无 db | trace_view flow / 时间启发 | CSV（L1 段） |
| Tier 0 | 仅 trace_view.json（esm2 实况） | trace_view flow | 无（相关规则降级） |

实测规律：operator_details.csv 存在 ⇔ kernel_details 有 Input/Output Shapes 列（12 模型无一例外）；Call Stack 列在文件存在时 100% 健康，断桥主形态是**文件缺失**，真正的列断桥**按算子类**发生（torch.jit.script 行栈为空，SE3 4.9 万行实证，shape 反推补偿）。同名 db 有两种 schema（全量 vs host-only），**建图前必须探测表存在性**。

### 4.3 桥健康报告（建图时即报）

| 指标 | 定义 |
|---|---|
| execute 配对率 | 有 execute 边的 DeviceOp ÷ 总数（按采集档位给出预期基线） |
| call 覆盖率 | 有 call 桥的 AtenOp ÷ 总数，**按算子类分桶**（jit.script/codegen 类单独统计） |
| shape 对齐率 | cluster 真实 shape 与捕获 shape 匹配比例（跨 run 对齐质量） |
| 锚一致率 | cluster rollup 与 op_statistic/api_statistic 一致比例（<100% = 建图 bug，阻断） |

### 4.4 迭代与重复执行

捕获图给出结构（去重后的算子图）；profiling 给出实例（执行了 N 次）。**迭代 = 实例序列的周期性重复**（8 步去噪 × 34 块、decode 28 层 × N 步——实例全部落在图节点的 cluster 上，count 即"步数 × 层数"的观测值）。环检测在 dataflow 投影上做（迭代环 = 误差放大的结构载体，精度类子问题消费）；采集多为单步设计时，步间方差为盲区——图携带"采集能力声明"，多步采集进下轮采集建议。

## 5. 根因定位：偏差计算

### 5.1 原则

**异常 = 观测偏离期望**。先定义"应该是什么样"（期望态），"实际是什么样"（观测标注）对它的偏离随之可计算；模式匹配只是部分期望态的廉价实现，不是方法论本身。有了计算图为骨架，期望与观测两边都有了结构锚，偏差计算成为图上的确定性算法。

### 5.2 期望态与偏差度量（本图可计算的六种）

| 期望态 | 期望来源 | 偏差度量（图上算法） | 典型问题形态 |
|---|---|---|---|
| 执行单元 | 硬件规格（compute 类应在 AI Core 高效执行） | core_type / format 与算子类别不匹配 | AI_CPU 回退（单点杠杆最高、检测最确定） |
| 结构数量 | 捕获图结构（+可选 Line A 期望计数） | 观测 count ÷ 结构预期 的比值（偏离一个数量级即异常） | 每迭代重算、分块退化为逐行调用 |
| 语义贡献 | 所有计算应可达输出 sink | dataflow 投影上的不可达分析 | 死代码、无消费者的完整路径 |
| 时序依赖 | 依赖 DAG 的最短调度 | 关键路径上的非依赖等待（sync 暴露、传输暴露、调度空洞） | 同步点锁死流水、可重叠未重叠 |
| 形态成本 | shape→时间基线（需积累） | 实测 ÷ 预测 比值 | 实现次优、特定 shape 效率反转 |
| 迭代稳定性 | 循环结构 + 不变量（可选 Line A） | 不变量被每迭代重算；数值误差沿迭代环放大 | 循环不变量外提、精度降级风险前置 |

期望来源分两类：**自包含**（执行单元、语义贡献、时序依赖——不依赖额外输入，第一批实现）与**需约定**（结构数量、迭代不变量的期望值——依赖捕获图结构推导或阶段 2 的 Line A 期望标注）。

### 5.3 收益上限换算

- 设备侧偏差（冗余计算、回退、布局转换的设备时间）：收益上限 ≈ cluster total（不受流水重叠影响）
- host 侧偏差（暴露等待）：收益上限 = **关键路径差值**——被重叠的 host 时间自动不在关键路径上，结构性解决"self-time ≠ 收益"的手工推理
- 门禁标记：需用户授权（精度类）、环境死路（能力矩阵）、迭代放大风险（环）、依赖前序（优化交互）

### 5.4 候选对象（结构化，渲染成 candidates.md）

```yaml
id / 偏差类型 / 置信度（= 所用边与标注最低置信度）
sources: {line_a: [...], line_b: [...]}          # 双来源标注（沿用现格式）
evidence: {节点/边/cluster id + 溯源}             # 可下钻、可渲染
root_cause: {陈述 + 源码引用}
benefit: {per_segment 收益上限 + 模型 + 数字来源}   # regime 键继承自采集结构
status: active / masked / conditional            # masked: 被哪个候选掩盖；conditional: 可证伪重验条件
constraints / suggested_rewrites(fix_family 级提示)
```

文本 candidates.md 是渲染视图，结构是本体——三节结构与 `validate_analysis.py` 机检不变。`waste_class` 沿用现行十类浪费（①-⑩，见 waste_taxonomy.md），不另造分类体系。

## 6. 子问题视图（规则的消费面）

规则 = 某子问题投影上的偏差计算器。每条规则声明：消费的投影（层 × 边 × 标注）、依赖的桥与最低数据档、断桥降级路径、`match(graph) → 候选`、`fix_family`、`fix_context_spec`（修复所需最小上下文，上下文包按此抽取）。

示例（首批规则的自然形态）：

| 子问题 | 投影上的检测 | 收益模型 | fix_family |
|---|---|---|---|
| AI_CPU 回退 | 设备层 core_type 属性过滤 + 上下游 cluster | 簇时间 × 等价实现加速比 | 替换实现 / dtype 切换 / 等价改写 |
| 死代码 | dataflow 不可达 + 静态审计佐证 | 簇 total | 删除 / 跳过 |
| 循环不变量 | cluster count ÷ 迭代数 > 1 且输入不随迭代变 | count × avg | 外提 / 预计算缓存 |
| 同步暴露 | 时序投影关键路径上的 sync 边 | 路径差值（受 Free 上界约束） | 消除 / 延迟 / 异步化 |
| 融合候选 | FX 链上 avg < dispatch 开销的连续算子（DP 切分） | 链切分成本模型（含 tiling 修正、接口适配成本） | 融合 / 替换融合算子 |
| 布局转换 | GE 层 format 不匹配节点间的 trans 边 | trans 簇 total | 布局统一 / 格式常驻 |
| 精度降级 | dtype 过剩 + 迭代环放大评估 | kernel 时间模型（需授权门禁） | 分层降精度 |

规则实现为注册表 + 谓词函数（不需要 Datalog 引擎），每条规则配合成图 fixture 单测 + 历史工作区回归用例。

## 7. 02→03 接口：上下文包

Phase 3 的 agent 设计方案时消费**从证据子图渲染的有界上下文包**：

```
1. 根因卡    结构化陈述 + 证据链（每个断言 → 节点/边/cluster id → 原始来源）
2. 影响面    上下游 2 跳子图：紧凑表格（cluster/shape/avg/format）+ 按需图示
3. 静态审计  同一 op/scope 的全仓调用点枚举（源码检索）——决定 patch 作用域与失效模式
4. 数字包    before 数字 + 收益模型公式 + 输入（每步可复算；按 Segment 分账）
5. 约束包    迭代环（精度风险）/ 环境能力矩阵 / 部署约束（checkpoint 兼容等）
6. 行动提示  fix_family + 参数化点（融合→FX 链 shape 序列；外提→循环结构+不变输入；
            替换→op+dtype+shape+可用替代表）
```

纪律：信息组织最小单位是"**断言 + 支撑 + 溯源**"三元组；上下文包有大小上限（渲染约 100-200 行），超限给下钻句柄（`query_graph --candidate C5`）；实施载体不预设（实战有五种形态：harness patch / 源码重写 / 新文件 / 属性 patch / torch.compile），上下文包给选项不给假设。

## 8. 验证

### 8.1 图 diff（双用途）

- **L0 vs L1**（同代码、不同采集模式）：按 cluster 键 diff——簇集合与计数一致 → L1 算子级数据可信；不一致 → profiler 伪影，瓶颈判定以 L0 为准。替代现在的手工 L0/L1 交叉验证
- **优化前后**（不同代码、同采集模式）：同键簇时间对比、消失/新增簇（引入的转换拷贝自动暴露）、关键路径变化 → 收益对账；**masked 候选自动解锁**（掩盖项落地后重建图，masked 候选获得可量化画像）

### 8.2 历史工作区回归

磁盘上现存的模型工作区（`models/` 下的 SAM_3_test、sam3、SE3Transformer、Z-Image 等，含完整 profiling 与已知分析结论）作为规则引擎的**测试集**：规则对历史 profiling 重跑，以历史分析结论为 ground truth，统计按偏差类型的召回与误报。新规则准入必须在测试集上给出数字。

## 9. 落地路径

| 阶段 | 内容 | 验收 |
|---|---|---|
| 1 | `ir_build.py`：捕获骨架 + cluster 塌缩 + 标注落图 + 桥健康报告 + 首批规则（执行单元 / 可达性 / 时序） | 历史工作区命中已知候选（如 AI_CPU 回退、同步暴露）；锚一致率 100% |
| 2 | 迭代环检测 +（可选）Line A 期望标注 + 候选对象渲染 candidates.md | 计数对账命中实例（每迭代重算类候选） |
| 3 | 上下文包渲染器 + 图 diff 收益对账 + 03 接口约定 | 图 diff 与历史 A/B 数字一致；03 agent 消费试点 |

现有 8 个 parse 脚本保留（文本渲染视图与人工下钻工具）；`run_analysis.py` 演进为消费结构化候选渲染。每阶段独立可验证、可回退。

## 10. 开放问题

1. **跨 run 对齐**：dispatch 捕获与 profiling 分属两次运行，op 序列+shape 匹配的算法与置信度定标（2 的核心前置）
2. **shape 签名粒度**：全量 hash（严格但动态 shape 会碎）vs 角色维度（[B,S,H,D]，抗动态维度）——倾向后者
3. **GE 视图的适用边界**：eager 执行路径下 GE 图的确切含义与生成成本；哪些子问题真需要 GE 层而非 kernel 标注即可
4. **捕获开销**：dispatch 模式的运行时开销对时序类分析的影响（若显著，dispatch 只做结构捕获、时序以 profiling 为准）
5. **host-only db 的价值**（PYTORCH_API/PYTORCH_CALLCHAINS，Tier 2 补偿桥）
6. **形态成本基线**的积累机制（shape→时间回归需要按算子族积累数据）
7. **多 rank**：当前 12 模型全部单卡，多卡结构后置

## 附录 A：实例校验要点（留档）

v0.1-v0.3 迭代中对 `/home/likai/model_inference_opt/models/` 的实例校验结论，已吸收进正文，此处留档索引：

| 校验点 | 结论 | 正文落点 |
|---|---|---|
| db 普遍性 | 7/12 有 db，且同名文件两种 schema；5/12 无 db | §4.2 四档 |
| launch 精确性 | `CANN_API.connectionId ↔ TASK.connectionId` join 实测 97%+；`aclrtLaunchKernelWithHostArgs` 数 = kernel 数 | §3.2 execute 边 |
| Call Stack 现实 | 文件存在即 100% 健康；断桥主形态是文件缺失；按算子类断（jit.script 行栈空 4.9 万行）；全断是特例（with_stack 导出崩溃） | §4.2/§4.3 |
| Output Shapes | 与 operator_details.csv 100% 同现，producer↔consumer 字段匹配 | §2.4 |
| 捕获工具 | dump_tool 成熟（独立仓库、17+ 模型、dynamo/aot/dispatch/GE 四捕获、逐位一致）；dynamo 不能内联 ScriptModule → dispatch 兜底必配 | §2.2/§2.3 |
| Segment/regime | clip 四段名（interactive_bs1 等）即 regime 概念；SE3 段名混排 regime × L0/L1；候选收益按段申报是实践形态 | §3.1/§5.4 |
| 迭代主轴 | "步数 × 每步 × 层数"是分析产物的计量主轴（Z-Image 8 步 × 34 块、qwen 28 层 × N 步）；循环不变量候选高频；单步采集使步间方差成盲区 | §4.4 |
| 通用四桥 | Call Stack / Input Shapes / L0/L1 交叉 / 下发时序七模型全出现；降级桥是常态能力 | §4.3 |
| 实施载体 | 五种形态并存，不可预设 | §7 |
| 多卡 | 12 模型 communication.json 零命中 | §10 |

历史工作区验收锚点（阶段 1 用）：SAM_3_test 的 AI_CPU 回退簇（Transpose 82-90%，shape 指纹定位 rope.py）与同步暴露（SynchronizeStream 7,139ms）；Z-Image 的循环不变量（cap 分支 8 步恒同仍每步重算 ~460ms）；SE3 的 jit 断桥区（dispatch 兜底覆盖验证）。

## 附录 B：与现有资产的关系

| 现有资产 | 新架构中的角色 | 处置 |
|---|---|---|
| 8 个 `parse_*.py` | 文本渲染视图 + 人工下钻工具 | 保留不动 |
| `common.py` / `thresholds.py` | 映射基础设施 / 规则参数外置 | 保留 |
| `run_analysis.py` | 报告渲染层 | 演进：消费结构化候选渲染 |
| `line_a_report.py` / findings.yaml | Line A 产物 | 阶段 1 不动；阶段 2 可选加结构化期望字段 |
| `validate_analysis.py` | candidates.md 门禁 | 机检规则不变 |
| `merge_analysis.md` | 合并方法论 | 语义保留；合并动作逐步有图 join 支撑 |
| `dump_tool`（独立仓库） | 骨架捕获工具 | 升格为 02 的采集步骤（01 采集协议加一步） |
| `waste_taxonomy.md`（①-⑩） | `waste_class` 值域 | 保留沿用 |
