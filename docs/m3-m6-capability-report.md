# 明鉴 AOS · 代码维护能力阶段报告（M3–M6 对外版）

> 对外版 ｜ 2026-12-17
> 阶段性披露：仅覆盖 M3–M6 代码维护能力，非明鉴 AOS 完整能力清单
>
> [English](m3-m6-capability-report.en.md)

> **阅读前必读**
> - 本报告是明鉴 AOS 的**阶段性能力披露**，仅盘点 **M3–M6 代码维护能力**，不代表明鉴 AOS 的完整能力清单。
> - **M1 记忆检索、M2 脱敏摘要、个人网关、工具总线等 AOS 本体能力暂未纳入本报告，也未在本次公开**；记忆系统后续发布，不预先承诺时间。
> - 本报告中的 54 项是**对外披露口径**，不代表这些工具已随仓库发布或可直接下载；当前公开可用的内容以 [明鉴 AOS 主页](https://github.com/mingjian-aos) 列出的仓库为准。
> - 工具能力以实际版本为准；本报告不构成交付或时间承诺。

## 当前公开现状

| 状态 | 内容 |
|:--|:--|
| 已公开可安装 | `mingjianaoscluster` 多岗位 Agent 集群协作套件（基于 DeepSeek Harness，MIT） |
| 已公开证据/数据 | `acd-callgraph`、`dsh-callgraph` 调用图及验证脚本 |
| 本次报告披露范围 | M3–M6 的 54 项代码维护能力（阶段性能力盘点，不等于已发布工具） |
| 暂未公开 | AOS 本体（网关、工具总线、权限、任务、长期记忆等核心）、M1 记忆检索、M2 脱敏摘要 |

---

## 一、能力总览

明鉴 AOS 是面向代码智能的 **Agent 操作系统**（工具总线 · 权限 · 任务 · 长期记忆 · 个人网关）。本报告为阶段性对外披露，仅盘点其中 **M3–M6 的代码维护能力**：把「理解代码 → 改前影响面 → 审核落盘 → 改后验证 → 交付门禁 → 运行诊断 → 反馈闭环」做成了可调用的工具集。

| 模块 | 定位 | 对外能力项 |
|:--|:--|--:|
| **M3 理解与影响面** | 看得懂代码、算得清影响 | 24 |
| **M4 质量门禁与落盘** | 改得安全、交付得过关 | 11 |
| **M5 变更智能** | 改前算影响、改后知返工 | 5 |
| **M6 工程化诊断** | 图/索引/检测/长任务 | 11（其余能力可按私有库专项定制） |
| entry 入口 | 工具发现与一键诊断 | 3 |
| **本报告口径合计（阶段性披露）** | | **54** |

> 统计截至 2026-12；M6 中面向平台运维的自诊断能力不在本报告口径内，可按私有库专项定制方向评估（见第九节）。

---

## 二、M3 理解与影响面（24）

| # | 工具 | 功能 |
|--:|:--|:--|
| 1 | `search_code` | 用自然语言/中文描述找代码：全文检索 + 向量检索双路（支持指定代码库） |
| 2 | `scan_repo` | 按已知缺陷模式全库扫描，返回匹配位置 + 风险等级 |
| 3 | `impact_analysis` | 改前影响追踪：调用链（forward / both）→ 受影响接口 + 分层自测清单；支持同名消歧 |
| 4 | `direct_deps` | 1-hop 直接依赖面：imports / importers / callers / callees，带证据等级（避免深层远房放大） |
| 5 | `call_relations` | 两合一：1-hop 直接依赖关系 / 递归调用树（≤5 层） |
| 6 | `architecture_analyze` | 自动划分模块 → 构建依赖图 → 标注关键路径 → 分析数据流 |
| 7 | `cross_lang_scan` | ctypes / pybind11 / cffi 边界 + protoc 代码生成扫描 |
| 8 | `query_cross_lang` | 跨语言影响查询（inbound 谁调我 / outbound 我调谁） |
| 9 | `build_cross_lang_edges` | 5 类跨语言边界（JNI / Rust FFI / Swift / IDL / Python FFI）符号级匹配 → 跨语言调用边 |
| 10 | `cross_repo_import` | 项目群跨库依赖图（CMake target_link / find_package / add_subdirectory → header_deps） |
| 11 | `pattern_scan` | 修复后按缺陷模式全库扫同类问题 + 位置清单 |
| 12 | `build_acd_graph` | 构建三层标注调用图：宏展开层 + 静态边层 + 运行期层，另含 LLM 推断边兜底（带交叉验证） |
| 13 | `query_call_graph` | 查询三层标注调用图（多跳、每边带来源标注） |
| 14 | `c_layer_cross_validate` | 推断边交叉验证（多源命中）+ 形态校验，防模型假边 |
| 15 | `build_asm_map` | 汇编源码（call/bl/jmp）∪ 反汇编目标文件 → 汇编调用映射表 |
| 16 | `compile_db_query` | 查单文件编译参数：include 路径 + 宏定义 + 编译命令 |
| 17 | `build_index` | 建库三合一：检索索引 / TS 语义边 / 编译数据库（支持增量） |
| 18 | `debug_fts5` | 全文索引 vs 向量索引覆盖对账 + 抽样命中率 |
| 19 | `generate_fate_targets` | FATE 测试目标清单生成：解析 tests/fate/*.mak → 去重目标 → 可选可跑性探活 |
| 20 | `run_fate_trace` | FATE 端到端跑测管道：插桩编译 → exe 替换 → 批量跑测 → 解析 → 合流 |
| 21 | `precision_flow_scan` | 数值精度截断扫描：只报 int 数据流进入 float 上下文的截断，附类型传播链 |
| 22 | `state_lifecycle_trace` | 结构体字段跨文件生命周期：写点 → 失效操作（seek/close/realloc）→ 读点 |
| 23 | `analyze_io_calls` | 媒体 IO 调用序列视图（FFmpeg avio_* 场景）：调用点 + 循环嵌套 + seek 后位置漂移标记 |
| 24 | `analyze_bound_usage` | 边界变量使用视图（FFMIN 限界场景）：限界基准 / 边界限幅包裹 / 裸用 三分类 |

---

## 三、M4 质量门禁与落盘（11）

| # | 工具 | 功能 |
|--:|:--|:--|
| 1 | `audit_code` | 代码审核：编译 + 静态规则集 + 安全扫描 + 行尾一致性 → 违规列表 + 修复建议 |
| 2 | `write_code` | 审核后落盘：先审核通过再写；自动备份、大小突变拦截；支持大文件与修复记录沉淀 |
| 3 | `check_write_target` | 写前保护判定：生产数据文件 → block/allow + 备份/隔离/四步写建议 |
| 4 | `diagnose_error` | GCC/Clang 编译错误解析 → 技能库匹配 → 定位行号 + 修复 diff + 置信度 |
| 5 | `comment_drift` | 注释断言 vs 代码实现漂移检测 |
| 6 | `gen_test` | 解析函数签名 → 生成边界/异常/正常用例 → 编译执行 → 对比输出 |
| 7 | `perf_regression` | 与预录基准对比耗时 → delta 判定（通过/警告/严重 + 百分比） |
| 8 | `check_deps_security` | 依赖安全检查三合一：CVE / Python 兼容 / GPL 许可证 |
| 9 | `debug_build_check` | 增量编译沙箱：隔离 worktree + 应用补丁 → configure → make 受影响目标 → PASS/FAIL |
| 10 | `debug_output_drift` | 输出漂移预期管理：预期面测试分类（预期内绿 / 预期外红）+ 相邻回归面无漂移判定 |
| 11 | `pre_delivery_check` | 交付前七项自检（确定性）：直调链路 / 逐字段比对 / 自述-实测 diff / 全量扫描 / 失败路径 / 先红留痕 / 工具取证 |

---

## 四、M5 变更智能（5）

| # | 工具 | 功能 |
|--:|:--|:--|
| 1 | `semantic_impact` | LLM 批量评估函数体变化对每个 caller 的语义影响（判定 + 原因 + 严重度） |
| 2 | `select_tests` | 变更集 → 应跑测试集合（测试索引直接映射 + 调用图反向传播 + 边分级排序） |
| 3 | `repair_history` | 函数 30 天内修复历史 → 重复修复告警 |
| 4 | `cross_repo_impact` | header_deps → BFS 传播（≤3 层）→ 受影响项目/文件及影响级别（直接调用 / 仅 include） |
| 5 | `debug_fix` | 修复结构两合一：`plan` 落点地图（传播面）/ `coverage` 改后 diff 覆盖审计（INCOMPLETE / PLAN_GAP / REVIEW / COVERED） |

---

## 五、M6 工程化诊断（本报告口径 11 项）

| 工具 | 功能 |
|:--|:--|
| `task_submit` | 长任务提交到统一队列，立即返回 task_id |
| `task_status` | 轮询任务进度（queued / running / ok / error / interrupted） |
| `task_result` | 取完整结果 |
| `watch_workspace` | 工作区增量索引守护：变化检测 → 自动增量（只增量、防锁冲突） |
| `debug_acd` | 调用图体检三合一：健康度 / 两版图 diff / 建图前陈旧检查 |
| `debug_link_integrity` | 调用链断链检测：反向 BFS → 断点分类 + 处置分级 + 补跑清单 |
| `debug_index_audit` | 索引面审计：文件归属四查 + 不在原因分类 + 遗漏清单 |
| `suspect_list` | 证据合成：显式起点聚合调用图 / 数据流 / 类型证据 → 嫌疑列表（强/弱证据分级） |
| `enumerate_observables` | 观测点枚举：可观测输出 / 状态值 + 正常范围 + 异常形态 |
| `debug_detector` | 检测通道产物查询（UB / fuzz / 竞态），含时效降档 |
| `debug_regression_suite` | 功能回归套件入口：队列串行执行，返回全绿判定 |

> 其余 M6 能力面向平台自身的运行诊断与自观测（服务探活、线程栈、日志/指标/告警、版本生效、管道自检等），不对外列出；同类思路可针对私有库做专项定制，见第九节。

---

## 六、entry 入口（3）

| 工具 | 功能 |
|:--|:--|
| `tools_recommend` | 描述场景 → 意图路由 → 推荐最合适工具 + 理由 + 置信度 |
| `diagnose` | 一条命令：意图路由 → 并行诊断 → 代码搜索 → 审核 → 聚合报告 |
| `tool_detail` | 按需拉取某工具完整描述 / 参数 / 示例 / 返回 |

---

## 七、代码维护全链路能力地图

| 阶段 | 要做的事 | 工具链 |
|:--|:--|:--|
| **0 接手** | 建索引、懂架构 | `build_index` → `architecture_analyze` → `build_acd_graph` / `build_asm_map` / `build_cross_lang_edges` / `cross_repo_import` → `generate_fate_targets` |
| **1 找代码** | 找代码 / 已知缺陷模式 / 调用关系 | `search_code` / `scan_repo` / `query_call_graph` / `call_relations` / `direct_deps` / `query_cross_lang` |
| **2 改前** | 影响面、该测哪些、改动落点 | `impact_analysis` → `direct_deps` → `semantic_impact` → `select_tests` → `cross_repo_impact` → `debug_fix(plan)` → `suspect_list` / `enumerate_observables` |
| **3 改与落盘** | 审核 + 写前保护 | `check_write_target` → `write_code`（内嵌 `audit_code`）→ `audit_code` / `comment_drift` / `diagnose_error` / `check_deps_security` |
| **4 改后验证** | 测试 / 编译 / 漂移 / 回归 | `gen_test` / `perf_regression` / `debug_build_check` / `debug_output_drift` / `pre_delivery_check` / `debug_regression_suite` / `pattern_scan` |
| **5 交付后运维** | 索引健康与诊断 | `watch_workspace` / `debug_acd` / `debug_link_integrity` / `debug_index_audit` / `debug_detector` |
| **6 长任务** | 重型分析不截断 | `task_submit` → `task_status` → `task_result` |

**典型链路（改一个函数）**：
`search_code` → `impact_analysis + direct_deps + semantic_impact` → `select_tests` → `check_write_target + write_code/audit_code` → `gen_test / debug_build_check / perf_regression / debug_regression_suite` → `pre_delivery_check` → `watch_workspace / debug_acd` → `pattern_scan`。

---

## 八、核心优势

### 1. 不是「猜」，是「图」——三层标注调用图
- 宏展开层 + 静态边层 + 运行期层三层标注，LLM 兜底推断，且有交叉验证 + 形态校验防假边；
- 跨语言 5 类边界（JNI / Rust FFI / Swift / IDL / Python FFI）符号级打通，双向查询「谁调我 / 我调谁」；
- 断链可查：断点分类 + 处置分级，盲区显式标注。

### 2. 影响面精确到「直接依赖面」与「接口」
- 1-hop 直接依赖面（imports ∪ importers ∪ callers），带证据等级，避免深层远房把影响面放大；
- 依赖链可追溯 + 分层自测清单；接口面以端点清单为唯一口径，无法确定时显式标「不可用」，不返回假 0；
- 测试选择基于测试索引 + 调用图反向传播 + 边分级衰减排序。

### 3. 审核不是建议，是门禁
- 写入前必须先过审核，通过才落盘；自动备份 + 大小突变拦截；生产数据写前保护（block/allow）；
- 交付前七项确定性自检：直调链路 / 逐字段比对 / 自述-实测 diff / 全量扫描 / 失败路径 / 先红留痕 / 工具取证——「说通过了」有据可查。

### 4. 修复有结构、有闭环
- 改前落点地图（传播面）→ 改后 diff 覆盖审计（INCOMPLETE / PLAN_GAP / REVIEW / COVERED）；
- 改后验证链：增量编译沙箱 → 输出漂移预期面判定 → 性能基线回归 → 功能回归套件 → 同类缺陷全库扫描；
- 修复历史 30 天查重，防「刚修过又坏」。

### 5. 证据分级、可失败判据
- 嫌疑列表把调用图 + 数据流 + 类型证据聚合，强证据与弱证据分开（单源低置信不喧宾夺主）；
- 观测点枚举给出可观测值 + 正常范围 + 异常形态，用于可证伪判定；
- 推断边交叉验证 + 形态校验：模型推断的边也要过校验才计入。

### 6. 自适应扩展：多语言、跨库、多工作区
- C/C++（含宏/汇编）、Python、TS/JS、JNI/Rust/Swift/IDL 等跨语言边界；
- CMake 项目群跨库依赖与传播；核心工具统一支持 `workspace` 参数（外部库与默认库隔离）。

### 7. 长任务队列：重型分析不截断
- 长任务进入统一队列（单 worker FIFO 串行），立即返回 task_id，可轮询、可恢复；
- 回归套件同队列串行，天然避免并发索引锁争用导致的假失败。

### 8. 数据与写入安全
- 写前判定生产数据（block/allow + 备份/隔离建议）；
- 审核后写入 + 自动备份 + 大小突变检查；依赖安全检查（CVE / 兼容 / 许可证）。

### 9. 生态自省：工具发现与一键诊断
- `tools_recommend` / `diagnose` / `tool_detail` 三个入口，让 Agent 先「选对工具」再干活；
- 调用图体检、索引面审计、断链检测可自查体系状态。

---

## 九、附录：按私有库专项定制的说明（可选）

> 本节属于评估/定制方向说明，不是本报告的公开能力或默认交付范围。

M6 的定位是「工程化诊断层」：诊断对象是**代码库、构建、索引、调用图、测试面**本身。它有两个面：

1. **本报告口径 11 项**（本文第五节）：调用图体检 / 断链检测 / 索引面审计 / 检测通道查询 / 证据合成 / 观测量枚举 / 长任务队列 / 工作区守护 / 回归套件入口。
2. **平台内部自观测类**（服务探活、线程栈、日志指标告警、版本生效、管道自检等）不在本报告披露清单内，但同架构可按客户**私有库**做专项定制，常见方向：
   - 私有库的索引面审计规则（按私有目录/构建系统/语言适配）；
   - 调用图断链适配（私有构建系统、宏体系、汇编/FFI 边界）；
   - 检测通道规则（UB / fuzz / 竞态，按私有库特性定制）；
   - 回归套件白名单与基线（按私有测试体系接入）；
   - 长任务队列与工作区守护（按私有库规模/协作方式配置）。

**落地方式**：先对私有库做一次现状评估（索引覆盖率 / 编译数据库 / 测试面 / 调用图完整度），再按需定制；属于按项目评估交付的定制能力，不是开箱即用。

---

## 十、说明

- 本报告为阶段性对外能力披露，统计截至 2026-12；仅覆盖 M3–M6，不构成交付或时间承诺；工具能力以实际版本为准。
- M3–M5 与 M6 通用 11 项、entry 3 项共 54 项为本报告口径的阶段性披露清单，不代表这些工具已随仓库发布或可直接下载；平台自观测类诊断能力不在本清单内（可定制，见第九节）。
