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

### 其中一块：ACD 引擎（两条产线）

**一个引擎，两次落地。** 方法不变：多源各自出证，再合流成函数级调用图；变的是某一语言里有哪些源可用。

| 产线 | 工程 | 出证的源 | 规模 |
|:--|:--|:--|:--|
| C / C++ | FFmpeg 9.1-dev | 静态解析（含宏展开）· 运行时插桩 · 反汇编 · 函数指针注册表 | `114,175 边` · `38,697 callers` · `30,259 边由 ≥2 源确认` |
| TypeScript | DeepSeek Harness（Cordis 插件体系） | `tsc` 静态 · 运行时插桩 · 注册表人工判词（`static-reg`） | `58,343 边` · `34,911 节点` · `2,278 边双证`（3.90%） |

TS 产线**没有汇编层**，第四源退化成 119 条人工判词——因为 JS/TS 的声明式注册没有调用语句，静态解析和运行时插桩都看不见它。这是两条产线的真实差异，不是同构复刻：C 侧三源分账 `58,150 / 58,343 = 99.67%` 落在静态侧，TS 侧双证率只有 3.90%，因为运行时覆盖远小于 C。

两个仓各自成套发布：方法、图、查看器、验证脚本、口径文档随图一起走，边 / 节点 / 来源计数可当场复算，已知盲区（含 TS 侧匿名聚合桶占 27.6%、动态派发不可测）写在长处前面。

### 我们守的规矩

- **没有分母的数字不算结果。**
- **已知边界写在长处前面。**
- **假阳性过滤与未解析边也公开。**
- **修正按版本走，不静默覆盖。**

### In English

**Mingjian AOS** is an Agent OS for code intelligence — tool bus, permissions, tasks, long-term memory, personal gateway. No model of our own, no IDE.

Six internal modules: **M1 memory retrieval** (turns stored verbatim, retrieval only addresses which turn; hard injection budget of 3 items / 800 chars), **M2 redacted summarization** (two-layer redaction, ≤80-char summaries pre-cached at write time), **M3 code understanding** (index, call graphs, architecture and data flow), **M4 audit & repair** (compile + 51 static rules + transactional fixes), **M5 change impact** (semantic impact, test selection, cross-repo propagation), **M6 observability** (metrics, alerts, graph health, pipeline self-checks).

**ACD** — the call-graph engine inside M3 — is the first module we published, not the whole of it. **One engine, two productions**: the method is the same (each source vouches for its edges, then they are fused), what changes is which sources exist for a given language. On FFmpeg 9.1-dev (C/C++): static parsing with macro expansion, runtime instrumentation, disassembly, function-pointer registry — `114,175` edges / `38,697` callers / `30,259` edges confirmed by ≥2 sources. On DeepSeek Harness (TypeScript): `tsc` static analysis, runtime instrumentation, and a human-adjudicated registry graft — `58,343` edges / `34,911` nodes / `2,278` double-sourced edges (3.90%). The TS line has no disassembly layer, and its fourth source shrinks to 119 adjudicated edges, because declarative registration in JS/TS carries no call statement and is invisible to both static analysis and instrumentation.

Rules we keep: a number without its denominator is not a result; known limits before strengths; false-positive filters and unresolved edges are published too; corrections are versioned, never silently overwritten.

### Contact

`mingjian_aos@163.com`

---

<sub>已发布：<code>acd-callgraph</code> v4.0（CC BY 4.0 数据与文档 / MIT 脚本）· <code>dsh-callgraph</code> v1.0（含 Release 图包）｜下一份：记忆模块（M1–M2）技术报告</sub>
