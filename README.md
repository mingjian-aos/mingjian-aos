<div align="center">

# 明鉴 AOS · Mingjian AOS

**面向代码智能的 Agent 操作系统**：工具总线 · 权限 · 任务 · 长期记忆 · 个人网关

不做模型，不做 IDE。让 Agent 在自己那台机器上把「读代码、改代码、证明改对了」干完。

</div>

---

### 六个模块

内部分 M1–M6。**M3 里的调用图引擎（ACD）是其中最先公开的一块**，不是全部。

| 模块 | 干什么 | 公开痕迹 |
|:--|:--|:--|
| **M1 记忆检索** | 对话级永久记忆：原文入库、索引寻址、原样交付。三层调度（L1 语义 / L2 关联 / L3 全文），前置 L0 路由；注入硬上限 3 条 / 800 字、跳过最近 10 轮 | 技术报告待发布：寻址命中@3 `98.98%`（98 条私有集）、检索 `2236 ms`（GTX 1650 4 GB） |
| **M2 脱敏摘要** | 出站内容双层脱敏（策略接口 + 正则兜底五类：身份证 / 手机 / 邮箱 / API Key / 座机），写入时异步生成 ≤80 字摘要，检索直接读预缓存 | 同上报告 §4 |
| **M3 代码理解** | 索引、调用图、架构与数据流、模式与生命周期扫描，27 个工具 | `acd-callgraph` v4.0、`dsh-callgraph` v1.0 |
| **M4 审核与修复** | GCC 编译 + 51 条静态规则 + 安全扫描 + 行尾一致性；修复走事务，改动可回滚，11 个工具 | 暂无公开件 |
| **M5 变更影响** | 语义级影响评估、应跑测试选择、跨仓影响传播、修复历史重复告警，6 个工具 | 暂无公开件 |
| **M6 观测与自检** | 指标、告警、图健康、任务队列，以及整条工具链路的自检，47 个工具 | 暂无公开件 |

本地能力网关当前注册 94 个工具（M3 27 / M4 11 / M5 6 / M6 47 + 3 个入口）。写类工具走「提交 → 审核 → 提交或驳回」的闸门，不直接落盘。

### 其中一块：ACD 引擎

多源合流的函数级调用图：静态解析（含宏展开）∪ 运行时插桩 ∪ 反汇编 ∪ 函数指针注册表分析，四条源各自出证，再合流。

FFmpeg 9.1-dev 上端到端跑通：`114,175 边` · `38,697 callers` · `30,259 边由 ≥2 条独立源确认`。

TS 版本（DeepSeek Harness，Cordis 插件体系）单独成仓：`58,343 边` / `34,911 节点`，附 Release 图包、抽检记录与已知盲区清单。

方法、图、查看器、验证脚本和口径文档随图一起发，边 / 节点 / 来源计数可当场复算。

### 我们守的规矩

- **没有分母的数字不算结果。**
- **已知边界写在长处前面。**
- **假阳性过滤与未解析边也公开。**
- **修正按版本走，不静默覆盖。**

### In English

**Mingjian AOS** is an Agent OS for code intelligence — tool bus, permissions, tasks, long-term memory, personal gateway. No model of our own, no IDE.

Six internal modules: **M1 memory retrieval** (turns stored verbatim, retrieval only addresses which turn; hard injection budget of 3 items / 800 chars), **M2 redacted summarization** (two-layer redaction, ≤80-char summaries pre-cached at write time), **M3 code understanding** (index, call graphs, architecture and data flow), **M4 audit & repair** (compile + 51 static rules + transactional fixes), **M5 change impact** (semantic impact, test selection, cross-repo propagation), **M6 observability** (metrics, alerts, graph health, pipeline self-checks).

**ACD** — the call-graph engine inside M3 — is the first module we published, not the whole of it: multi-source fusion of static parsing (with macro expansion), runtime instrumentation, disassembly and function-pointer registry analysis. Validated on FFmpeg 9.1-dev (`114,175` edges · `38,697` callers · `30,259` edges confirmed by ≥2 independent sources), and on DeepSeek Harness in TypeScript (`58,343` edges / `34,911` nodes).

Rules we keep: a number without its denominator is not a result; known limits before strengths; false-positive filters and unresolved edges are published too; corrections are versioned, never silently overwritten.

### Contact

`mingjian_aos@163.com`

---

<sub>已发布：<code>acd-callgraph</code> v4.0（CC BY 4.0 数据与文档 / MIT 脚本）· <code>dsh-callgraph</code> v1.0（含 Release 图包）｜下一份：记忆模块（M1–M2）技术报告</sub>
