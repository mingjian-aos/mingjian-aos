<div align="center">

# 明鉴 AOS · Mingjian AOS

**面向代码智能的 Agent 操作系统**：工具总线 · 权限 · 任务 · 长期记忆 · 个人网关

不做模型，不做 IDE。让 Agent 在自己那台机器上把「读代码、改代码、证明改对了」干完。

<sub>**当前状态**：目前公开的是两块调用图产物（图、验证脚本、口径文档，数据/文档 CC BY 4.0、脚本 MIT），以及独立发布、可直接安装的 **多岗位集群协作套件**（[mingjianaoscluster](https://github.com/mingjian-aos/mingjianaoscluster)，基于 DeepSeek Harness，MIT）。AOS 本体——网关、工具总线、记忆模块等核心——尚未发布，代码后续陆续发布，不预告时间。所以这里不是 AOS 本体下载站，别找 AOS 核心安装包。<br>**想要评估或试用**：开 issue 说明用途与场景，能给的会给，不能给的直说。<br>**关于开放**：**AOS 本体不会完全开源**：未来可能开放的只是面向个人开发者的一部分功能与权限，标准固定——能在单机离线跑、不依赖外部服务、能连边界清单一并验证；即便放出，也是个人非商用许可，不是全开放。核心模块（如永久记忆）不在开放范围内。开哪些不预先列清单，给判据与许可，不给时间表。</sub>

</div>

📄 **阶段性能力报告（M3–M6 对外版，2026-12-17）**：[中文](docs/m3-m6-capability-report.md) ｜ [English](docs/m3-m6-capability-report.en.md) —— 阶段性对外披露，仅覆盖 M3–M6 代码维护能力；M1–M2 记忆检索/脱敏摘要与 AOS 本体尚未纳入本次报告，也不代表相关工具已发布。

---

### 四个仓分别是什么

这一页本身也占一个仓（GitHub 的 profile README 机制），加上两块公开产物和一个公开的多岗位集群协作套件，一共四个：

| 仓 | 是什么 | 里面有什么 |
|:--|:--|:--|
| `mingjian-aos` | 这一页的承载仓 | 定位、六个模块、网关、开放边界；README + M3–M6 阶段报告文档，没有代码 |
| `acd-callgraph` | M3 调用图引擎的 **C / C++** 落地 | 函数级图数据、查看器切片、验证脚本、口径文档、Release 图包 |
| `dsh-callgraph` | 同一引擎的 **TypeScript** 落地 | 同上；另附自洽判据与抽检留痕 |
| `mingjianaoscluster` | 多岗位 Agent 集群协作套件（基于 DeepSeek Harness，Windows） | 中枢调度 + 常驻多岗、共享任务看板与审计链、跨岗可靠投递、岗位笔记、提示词模板、幂等安装脚本与两层冒烟测试 |

**AOS 本体（网关、工具总线、记忆模块等核心）的代码不在这里。** 公开的是它的证据面——图、脚本、判据、口径；新的多岗位集群协作套件是独立发布的一块，不是 AOS 核心本体。这样分是为了让每个数字都能回落到一个具体的仓和一次具体的提交，而不是让这一页充当产品页。

### 六个模块

内部分 M1–M6。**M3 里的调用图引擎（ACD）是其中最先公开的一块**，不是全部。

**M1 记忆检索**
对话级永久记忆：原文入库、索引寻址、原样交付；检索只负责找到是哪一轮，要原话时显式授权、一字不减。注入侧有硬预算，宁少勿撑。

**M2 脱敏摘要**
出站内容双层脱敏（策略接口 + 正则兜底）；摘要写入时生成、检索读预缓存，不占检索路径；代码内容跳过，避免破坏语义。

**M3 代码理解**
四条能力，共用一份索引：

- **代码检索**——按标识符、关键字、文件路径、代码片段定位；全文索引与向量召回两路并查，返回函数、文件、位置与相关度。不做自然语言问答式检索。
- **调用图**——多源合流出函数级图，支持上下游 BFS 查询；动态派发（回调、注册表）的可见度按边标注，测不出的明说测不出。
- **架构与数据流**——自动划分模块、构建依赖图、标关键路径，并给出**跨模块数据流**：哪个变量被谁读、被谁写、是否跨模块。
- **扫描**——按已知缺陷模式全库扫查（修好一处，找剩下几处）；跨语言边界（ctypes / pybind11 / protoc 生成代码）的影响核对。

**M4 审核与修复**
审核不是模型自评。代码还在生成时就被流式截停：攒成一块立刻送审，能真编译的语言直接跑编译器（C/C++ 走 GCC），其余走各自的语法与静态规则；工具链缺失的检查项标「跳过」，不冒充当通过。红了当场拦住，不让坏代码进下一步；修复不覆盖源码，出 diff 逐条确认；修完再扫全库同类。

**M5 影响分析**
改之前先看会影响谁：正向调用链（到端点）+ 反向调用者（谁在用我）、跨仓库的头文件与依赖传播、应当跑哪些测试（含全量兜底组）。同名多定义不猜，列成歧义清单；端点面无法评估时返回「不可用」而不是 0。

**M6 观测与自检**
指标、告警、图健康、任务队列，以及整条工具链路的自检——工具说自己 OK，也要能被证伪。

### 网关：两个入口，一套容错

个人网关把「一次请求」变成「一次受控执行」。它不做模型，只做路由与护栏：

- **两个入口**——日常聊天一条、生产 Agent 一条；同一套 OpenAI 兼容协议，各自有自己的模型选择与审核策略，端侧换模型不用改调用方。
- **多提供商可切换**——缺凭据或某家失败就换下一家，不让一次 5xx 打断整轮任务。
- **记忆注入有闸门**——注入带 token 预算、相关性闸门与硬超时；记忆侧自己出故障时熔断，不拖垮主回复。
- **工具调用容错**——不同模型吐出来的 tool_call 与报错格式先归一，缺字段兜底而不是抛错；同一工具反复调用、结果一模一样时**先告警再熔断**。判据只看结果哈希、不看参数：参数每轮都在变，看参数永远拦不住。告警直接注入到结果顶部，不当日志写完就算。
- **缓存**——同一请求命中即复用（严格键 + 相似阈值 + 有效期），重复写入跳过。
### 一条链：图 → 审核 → 落盘 → 验收

这些不是并列的功能清单，而是一条接得上的链，每一环都能失败、也能复算：

1. **图**——先知道谁调谁：多源合流出调用图，每条边带来源标注。
2. **影响面**——改之前算清波及：到端点的正向链、反向调用者、跨仓传播、该跑哪些测试。
3. **审核**——生成过程中截停，真编译器判定，红的不进下一步。
4. **落盘**——写类动作不直连磁盘：提交 → 审核 → 提交或驳回；覆盖前判受保护目标；原子写 + 备份，跨文件带 journal，进程中途死掉能恢复或回退；修复以 diff 为单位，可回滚，迭代有硬上限。
5. **验收**——交付前按固定卡点做确定性判定，不交给模型自评：断言里「自述值」逐字段对「实测值」，没带复现命令的断言不认；没先看到红的用例不算修好；再叠回归套件、输出漂移是否落在预期面内、性能 delta、分母重算并绑到当前图。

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
- **算不出来就说算不出来**，不留 0 冒充空集。
- **修正按版本走，不静默覆盖。**

### In English

**Mingjian AOS** is an Agent OS for code intelligence — tool bus, permissions, tasks, long-term memory, personal gateway. No model of our own, no IDE.

*Status: what is public today is the two call-graph deliverables (graphs, verification scripts, caliber documents; data/docs CC BY 4.0, scripts MIT) plus the independently released, ready-to-install **multi-role agent cluster suite** (`mingjianaoscluster`, built on DeepSeek Harness, MIT). The AOS core itself (gateway, tool bus, memory module) is not released yet; code will follow, without dates promised. This is not a download page for the AOS core. If you want to evaluate it, open an issue describing the use case — what can be shared will be shared, what cannot will be said plainly. **The AOS itself will not be fully open-sourced**: at most some personal-developer functions and permissions may be opened, by a fixed standard — it runs offline on one machine, needs no external service, and can be verified together with its list of limits. Even then it ships under a personal, non-commercial licence, not as a full open release. Core modules such as permanent memory stay out of scope. There is no published list of what will open; criteria and licences, no dates.*

- **M1 memory retrieval** — turns stored verbatim, retrieval only addresses which turn; the original text comes back only on explicit request.
- **M2 redacted summarization** — two-layer redaction on outbound content; summaries written once, read from cache on the retrieval path; code is exempt.
- **M3 code understanding** — one index, four uses: **code search** (locate by identifier, keyword, path or snippet; full-text index and vector recall combined — not a natural-language Q&A over code), **call graphs** (multi-source fusion with upstream/downstream BFS, dynamic dispatch labelled by edge), **architecture and data flow** (module partition, dependency graph, critical paths, cross-module reads and writes), and **scanning** (find the rest of the same defect class; check cross-language boundaries such as ctypes, pybind11 and protoc output).
- **M4 audit & repair** — the gate is a real compiler, not model self-review: code is intercepted mid-stream and compiled the moment a block is complete (GCC for C/C++), with syntax and static rules for the rest; a missing toolchain marks the check as skipped, never as passed. Fixes land as diffs, never as overwrites.
- **M5 impact analysis** — forward chain to endpoints and reverse callers, cross-repo propagation, which tests to run; ambiguous symbols are listed, never guessed; an unavailable endpoint surface is reported as unavailable, not as zero.
- **M6 observability** — metrics, alerts, graph health, task queue, and self-checks of the whole tool pipeline.

**The personal gateway** turns a request into a controlled execution. No model of its own — routing and guardrails only: two entrances (daily chat and production agent) over one OpenAI-compatible protocol, each with its own model choice and audit policy; provider failover when a key is missing or a backend fails; memory injection behind a budget, a relevance gate and a hard timeout, with a breaker so a memory-side failure cannot take the reply down; tool-call normalisation across providers (missing fields are filled instead of thrown), and an idle-loop breaker that watches result hashes rather than arguments — arguments churn every round, so argument-based checks never fire — warning first, then refusing, with the warning injected into the result itself rather than buried in a log; and answer caching keyed strictly with a similarity threshold and an expiry.
**One chain, not a list of features** — graph → impact → audit → write → acceptance, every link able to fail and to be recomputed: know who calls whom; compute the blast radius before editing; intercept code mid-generation and let a real compiler judge it; never let write-class actions reach the disk without review, atomic writes, a backup and a journal; and before delivery run deterministic acceptance checkpoints instead of asking a model to grade itself — asserted values are compared field by field against measured ones, an assertion without a reproduction command is not accepted, a bug never seen red does not count as fixed, and regression suites, output drift, performance deltas and denominators are all checked and bound to the current graph.

**ACD** is the call-graph engine inside M3, the first module we published, not the whole of it: each source vouches for its edges, then they are fused. The same method has landed twice — C/C++ and TypeScript — each in its own repository with its own graph, viewer, verification scripts and caliber documents. Where a language has no disassembly layer, calls that carry no call statement (declarative registration above all) can only be recovered by human adjudication; that is a structural blind spot, not an oversight.

Rules we keep: a number without its denominator is not a result; known limits before strengths; false-positive filters and unresolved edges are published too; something we cannot compute is reported as such, never as a zero; corrections are versioned, never silently overwritten.

**Four repositories, four jobs**: `mingjian-aos` carries this page and the M3–M6 staged report docs (a GitHub profile README — no code); `acd-callgraph` and `dsh-callgraph` carry the two landings of the same engine (C/C++ and TypeScript), each with its graph, viewer slices, verification scripts, caliber documents and a release bundle; `mingjianaoscluster` carries the published multi-role agent cluster suite built on DeepSeek Harness (Windows). The AOS core itself is in none of them: what is public is the evidence surface and this separate cluster suite, not the product core.

📄 **Staged capability report (M3–M6, external edition, 2026-12-17)**: [English](docs/m3-m6-capability-report.en.md) | [中文](docs/m3-m6-capability-report.md) — a staged disclosure covering M3–M6 only; M1–M2 memory retrieval / redacted summarization and the AOS core are not included and not released.

### Contact

`mingjian_aos@163.com`

---

<sub>已发布：<code>acd-callgraph</code> v4.0 · <code>dsh-callgraph</code> v1.0（含 Release 图包）｜下一份：记忆模块（M1–M2）技术报告（文档先行，代码随后）</sub>
