<div align="center">

# 明鉴 AOS · Mingjian AOS

**面向代码智能的 Agent 操作系统**：工具总线 · 权限 · 任务 · 长期记忆 · 个人网关

不做模型，不做 IDE。让 Agent 在自己那台机器上把「读代码、改代码、证明改对了」干完。

</div>

---

### 六个模块

内部分 M1–M6。**M3 里的调用图引擎（ACD）是其中最先公开的一块**，不是全部。

| 模块 | 干什么 |
|:--|:--|
| **M1 记忆检索** | 对话级永久记忆：原文入库、索引寻址、原样交付；检索只负责找到是哪一轮，要原话时显式授权 |
| **M2 脱敏摘要** | 出站内容双层脱敏（策略接口 + 正则兜底），摘要写入时生成、检索读预缓存 |
| **M3 代码理解** | 索引、调用图、架构与数据流、模式与生命周期扫描 |
| **M4 审核与修复** | 编译 + 静态规则 + 安全扫描的审核门；修复不覆盖源码，走 diff 确认 |
| **M5 变更影响** | 语义级影响评估、应跑测试选择、跨仓影响传播、重复修复告警 |
| **M6 观测与自检** | 指标、告警、图健康、任务队列，以及整条工具链路的自检 |

### 写操作的契约

Agent 能改代码，前提是先约束它怎么改。这一层是 AOS 的，不属于任何单个模块：

- **写类动作不直连磁盘**：先提交 → 审核 → 才提交或驳回；被驳回的改动不会留下半成品。
- **覆盖前先判目标**：受保护的生产数据一律拦下，给出备份 / 隔离目录等替代动作。
- **落盘是原子的**：写前备份、写后校验；跨文件改动带 journal，进程中途死掉能恢复或回退。
- **修复以 diff 为单位**：逐条确认、可回滚，迭代有次数硬上限，防死循环。

### 其中一块：ACD 引擎

函数级调用图引擎，方法是通用的：**多源各自出证，再合流成图**——静态解析（含宏展开）、运行时插桩、反汇编、注册表分析，哪几源可用取决于语言。

同一套方法落了两次地，各自成仓、各自成套发布（方法、图、查看器、验证脚本、口径文档随图一起走，边 / 节点 / 来源计数可当场复算）：

- `acd-callgraph` — C / C++
- `dsh-callgraph` — TypeScript

语言不同，源集合就不同：没有汇编层的语言里，声明式注册这类「无调用语句的调用」只能靠人工判词补边，这是结构性盲区，不是算法疏忽。具体数字、盲区清单与抽检记录写在各自仓里，不在这一页重复。

### 我们守的规矩

- **没有分母的数字不算结果。**
- **已知边界写在长处前面。**
- **假阳性过滤与未解析边也公开。**
- **修正按版本走，不静默覆盖。**

### In English

**Mingjian AOS** is an Agent OS for code intelligence — tool bus, permissions, tasks, long-term memory, personal gateway. No model of our own, no IDE.

Six internal modules: **M1 memory retrieval** (turns stored verbatim, retrieval only addresses which turn), **M2 redacted summarization** (two-layer redaction, summaries written once and read from cache), **M3 code understanding** (index, call graphs, architecture and data flow), **M4 audit & repair** (compile + static rules + security scan as a gate; fixes never overwrite source, they land as diffs), **M5 change impact** (semantic impact, test selection, cross-repo propagation), **M6 observability** (metrics, alerts, graph health, pipeline self-checks).

**The write contract** is what makes an agent allowed to touch code: write-class actions never hit the disk directly (submit → review → commit or reject), protected data targets are blocked before overwriting, writes are atomic with backup and a journal that survives a mid-flight crash, and repairs land as confirmable, revertible diffs with a hard iteration cap.

**ACD** — the call-graph engine inside M3 — is the first module we published, not the whole of it. The method is generic: each source vouches for its edges, then they are fused — static parsing with macro expansion, runtime instrumentation, disassembly, registry analysis, whichever exist for that language. The same method has landed twice, each in its own repository with its own graph, viewer, verification scripts and caliber documents.

Rules we keep: a number without its denominator is not a result; known limits before strengths; false-positive filters and unresolved edges are published too; corrections are versioned, never silently overwritten.

### Contact

`mingjian_aos@163.com`

---

<sub>已发布：<code>acd-callgraph</code> v4.0 · <code>dsh-callgraph</code> v1.0（含 Release 图包）｜下一份：记忆模块（M1–M2）技术报告</sub>
