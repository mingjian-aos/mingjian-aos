# Mingjian AOS · Code-Maintenance Capability Stage Report (M3–M6, External Edition)

> External edition | 2026-12-17
> Staged disclosure: covers M3–M6 code-maintenance capabilities only; this is not a complete capability list of Mingjian AOS

> [中文版](m3-m6-capability-report.md)

> **Read this first**
> - This report is a **staged capability disclosure** for Mingjian AOS. It inventories **M3–M6 code-maintenance capabilities only** and does not represent the complete capability list of Mingjian AOS.
> - **M1 memory retrieval, M2 redacted summarization, the personal gateway, the tool bus, and other AOS core capabilities are not included in this report and are not part of this public release.** The memory system will ship later, without a promised date.
> - The 54 items in this report reflect the **external disclosure scope only**. They do not mean these tools have been released in a repository or are directly downloadable. For what is publicly available today, refer to the repositories listed on the [Mingjian AOS homepage](https://github.com/mingjian-aos).
> - Tool capabilities are subject to the actual released version; this report is not a delivery or schedule commitment.

## Current Public Status

| Status | Content |
|:--|:--|
| Publicly installable | `mingjianaoscluster` multi-role Agent cluster collaboration suite (built on DeepSeek Harness, MIT) |
| Public evidence / data | `acd-callgraph`, `dsh-callgraph` call graphs and verification scripts |
| Scope of this report | 54 code-maintenance capabilities in M3–M6 (a staged capability inventory, not a claim that the tools are released) |
| Not yet public | AOS core (gateway, tool bus, permissions, tasks, long-term memory, etc.), M1 memory retrieval, M2 redacted summarization |

---

## 1. Capability Overview

Mingjian AOS is an **Agent operating system** for code intelligence (tool bus · permissions · tasks · long-term memory · personal gateway). This report is a staged external disclosure that inventories **only the M3–M6 code-maintenance capabilities**: it turns "understand code → pre-change impact surface → audit and write to disk → post-change verification → delivery gate → runtime diagnostics → feedback loop" into a callable toolset.

| Module | Focus | External capability items |
|:--|:--|--:|
| **M3 Understanding & impact surface** | Understand code and compute impact precisely | 24 |
| **M4 Quality gate & write-to-disk** | Change safely and pass delivery gates | 11 |
| **M5 Change intelligence** | Compute impact before change; detect rework after change | 5 |
| **M6 Engineering diagnostics** | Graph / index / detection / long-running tasks | 11 (other capabilities can be customized for private repositories) |
| entry | Tool discovery and one-command diagnostics | 3 |
| **Total under this report's scope (staged disclosure)** | | **54** |

> Statistics as of December 2026. The platform-operations self-diagnostics in M6 are outside this report's scope and can be assessed as private-repository customization directions (see Section 9).

---

## 2. M3 Understanding & Impact Surface (24)

| # | Tool | Function |
|--:|:--|:--|
| 1 | `search_code` | Find code by natural-language / Chinese description: full-text search + vector search (supports specifying a code repository) |
| 2 | `scan_repo` | Scan the whole repository by known defect patterns; return match locations + risk levels |
| 3 | `impact_analysis` | Pre-change impact tracing: call chain (forward / both) → affected interfaces + layered self-test checklist; supports same-name disambiguation |
| 4 | `direct_deps` | 1-hop direct dependency surface: imports / importers / callers / callees, with evidence grades (avoids inflation from deep distant relations) |
| 5 | `call_relations` | Two-in-one: 1-hop direct dependencies / recursive call tree (≤5 levels) |
| 6 | `architecture_analyze` | Automatic module partitioning → dependency graph → critical-path marking → data-flow analysis |
| 7 | `cross_lang_scan` | ctypes / pybind11 / cffi boundary + protoc code-generation scan |
| 8 | `query_cross_lang` | Cross-language impact query (inbound: who calls me / outbound: whom I call) |
| 9 | `build_cross_lang_edges` | Symbol-level matching across 5 cross-language boundary types (JNI / Rust FFI / Swift / IDL / Python FFI) → cross-language call edges |
| 10 | `cross_repo_import` | Cross-repository dependency graph for a project group (CMake target_link / find_package / add_subdirectory → header_deps) |
| 11 | `pattern_scan` | After a fix, scan the whole repository for similar issues by defect pattern + location list |
| 12 | `build_acd_graph` | Build a three-layer annotated call graph: macro-expansion layer + static-edge layer + runtime layer, with LLM-inferred fallback edges (cross-validated) |
| 13 | `query_call_graph` | Query the three-layer annotated call graph (multi-hop, each edge carries its source annotation) |
| 14 | `c_layer_cross_validate` | Cross-validation of inferred edges (multi-source hits) + shape validation to prevent model-generated false edges |
| 15 | `build_asm_map` | Assembly source (call/bl/jmp) ∪ disassembled object files → assembly call mapping table |
| 16 | `compile_db_query` | Query single-file compilation parameters: include paths + macro definitions + compile command |
| 17 | `build_index` | Three-in-one indexing: search index / TS semantic edges / compilation database (supports incremental builds) |
| 18 | `debug_fts5` | Full-text index vs vector index coverage reconciliation + sampled hit rate |
| 19 | `generate_fate_targets` | FATE test target list generation: parse tests/fate/*.mak → deduplicate targets → optional runnability probe |
| 20 | `run_fate_trace` | FATE end-to-end test pipeline: instrumented build → exe replacement → batch run → parse → merge |
| 21 | `precision_flow_scan` | Numeric precision truncation scan: reports only truncation where int data flows into a float context, with the type propagation chain |
| 22 | `state_lifecycle_trace` | Cross-file lifecycle of struct fields: write sites → invalidation operations (seek/close/realloc) → read sites |
| 23 | `analyze_io_calls` | Media IO call-sequence view (FFmpeg avio_* scenarios): call sites + loop nesting + post-seek position drift markers |
| 24 | `analyze_bound_usage` | Boundary variable usage view (FFMIN bounds scenarios): bounded baseline / boundary-clamped wrapping / raw use, three categories |

---

## 3. M4 Quality Gate & Write-to-Disk (11)

| # | Tool | Function |
|--:|:--|:--|
| 1 | `audit_code` | Code audit: compilation + static rule set + security scan + line-ending consistency → violation list + fix suggestions |
| 2 | `write_code` | Write after audit: audit must pass before writing; automatic backup; abrupt size-change interception; supports large files and repair-record capture |
| 3 | `check_write_target` | Pre-write protection decision: production data files → block/allow + backup/isolation/four-step write advice |
| 4 | `diagnose_error` | GCC/Clang compile-error parsing → skill-library matching → line location + fix diff + confidence |
| 5 | `comment_drift` | Drift detection between comment assertions and code implementation |
| 6 | `gen_test` | Parse function signature → generate boundary/exception/normal cases → compile and run → compare output |
| 7 | `perf_regression` | Compare latency against a pre-recorded baseline → delta verdict (pass/warning/critical + percentage) |
| 8 | `check_deps_security` | Three-in-one dependency security check: CVE / Python compatibility / GPL license |
| 9 | `debug_build_check` | Incremental build sandbox: isolated worktree + apply patch → configure → make affected targets → PASS/FAIL |
| 10 | `debug_output_drift` | Output-drift expectation management: expected-surface test classification (expected green / unexpected red) + no-drift verdict on adjacent regression surfaces |
| 11 | `pre_delivery_check` | Seven deterministic pre-delivery self-checks: direct-call chain / field-by-field comparison / claimed-vs-measured diff / full scan / failure paths / seen-red evidence / tool forensic evidence |

---

## 4. M5 Change Intelligence (5)

| # | Tool | Function |
|--:|:--|:--|
| 1 | `semantic_impact` | LLM batch assessment of a function-body change's semantic impact on each caller (verdict + reason + severity) |
| 2 | `select_tests` | Change set → tests to run (test-index direct mapping + call-graph reverse propagation + edge-tier ranking) |
| 3 | `repair_history` | 30-day function repair history → repeat-repair alert |
| 4 | `cross_repo_impact` | header_deps → BFS propagation (≤3 levels) → affected projects/files and impact level (direct call / include-only) |
| 5 | `debug_fix` | Fix structure two-in-one: `plan` target map (propagation surface) / `coverage` post-change diff coverage audit (INCOMPLETE / PLAN_GAP / REVIEW / COVERED) |

---

## 5. M6 Engineering Diagnostics (11 items under this report's scope)

| Tool | Function |
|:--|:--|
| `task_submit` | Submit a long-running task to the unified queue and immediately return a task_id |
| `task_status` | Poll task progress (queued / running / ok / error / interrupted) |
| `task_result` | Retrieve the complete result |
| `watch_workspace` | Workspace incremental-index daemon: change detection → automatic increment (incremental only, avoids lock conflicts) |
| `debug_acd` | Three-in-one call-graph health check: health / diff between two graph versions / staleness check before graph build |
| `debug_link_integrity` | Call-chain broken-link detection: reverse BFS → breakpoint classification + handling tiers + re-run checklist |
| `debug_index_audit` | Index-surface audit: four checks on file ownership + classification of reasons for absence + omission list |
| `suspect_list` | Evidence synthesis: aggregate call graph / data flow / type evidence from explicit starting points → suspect list (strong/weak evidence grading) |
| `enumerate_observables` | Observable enumeration: observable outputs / state values + normal ranges + abnormal shapes |
| `debug_detector` | Query detection-channel outputs (UB / fuzz / race), with freshness downgrade |
| `debug_regression_suite` | Functional regression-suite entry: serial queue execution, returns an all-green verdict |

> The remaining M6 capabilities are runtime diagnostics and self-observation for the platform itself (service liveness, thread stacks, logs/metrics/alerts, version activation, pipeline self-checks, etc.) and are not listed externally. Similar approaches can be customized for private repositories; see Section 9.

---

## 6. entry Entry Points (3)

| Tool | Function |
|:--|:--|
| `tools_recommend` | Describe a scenario → intent routing → recommend the most suitable tool + rationale + confidence |
| `diagnose` | One command: intent routing → parallel diagnostics → code search → audit → aggregated report |
| `tool_detail` | Fetch on demand a tool's full description / parameters / examples / return values |

---

## 7. Full Code-Maintenance Capability Map

| Stage | What to do | Tool chain |
|:--|:--|:--|
| **0 Onboarding** | Build indexes, understand architecture | `build_index` → `architecture_analyze` → `build_acd_graph` / `build_asm_map` / `build_cross_lang_edges` / `cross_repo_import` → `generate_fate_targets` |
| **1 Find code** | Find code / known defect patterns / call relations | `search_code` / `scan_repo` / `query_call_graph` / `call_relations` / `direct_deps` / `query_cross_lang` |
| **2 Before change** | Impact surface, tests to run, change targets | `impact_analysis` → `direct_deps` → `semantic_impact` → `select_tests` → `cross_repo_impact` → `debug_fix(plan)` → `suspect_list` / `enumerate_observables` |
| **3 Change & write** | Audit + pre-write protection | `check_write_target` → `write_code` (embeds `audit_code`) → `audit_code` / `comment_drift` / `diagnose_error` / `check_deps_security` |
| **4 Post-change verification** | Tests / build / drift / regression | `gen_test` / `perf_regression` / `debug_build_check` / `debug_output_drift` / `pre_delivery_check` / `debug_regression_suite` / `pattern_scan` |
| **5 Post-delivery operations** | Index health and diagnostics | `watch_workspace` / `debug_acd` / `debug_link_integrity` / `debug_index_audit` / `debug_detector` |
| **6 Long-running tasks** | Heavy analysis without truncation | `task_submit` → `task_status` → `task_result` |

**Typical chain (changing one function)**:
`search_code` → `impact_analysis + direct_deps + semantic_impact` → `select_tests` → `check_write_target + write_code/audit_code` → `gen_test / debug_build_check / perf_regression / debug_regression_suite` → `pre_delivery_check` → `watch_workspace / debug_acd` → `pattern_scan`.

---

## 8. Core Strengths

### 1. Not "guessing" — a graph: three-layer annotated call graph
- Three annotated layers — macro-expansion + static edges + runtime — with LLM fallback inference, cross-validation, and shape validation to prevent false edges;
- Five cross-language boundary types (JNI / Rust FFI / Swift / IDL / Python FFI) connected at symbol level, supporting bidirectional queries ("who calls me / whom I call");
- Broken links are inspectable: breakpoint classification + handling tiers, with blind spots explicitly marked.

### 2. Impact surface precise down to "direct dependency surface" and "interfaces"
- 1-hop direct dependency surface (imports ∪ importers ∪ callers) with evidence grades, avoiding inflation of impact by deep distant relations;
- Dependency chains are traceable + layered self-test checklist; the endpoint list is the sole basis for the interface surface, and when it cannot be determined it is explicitly marked "unavailable" instead of returning a fake 0;
- Test selection is based on test-index mapping + call-graph reverse propagation + edge-tier decay ranking.

### 3. Audit is not a suggestion — it is a gate
- Writing must pass audit first; only then does it reach disk; automatic backup + abrupt size-change interception; pre-write protection for production data (block/allow);
- Seven deterministic pre-delivery self-checks: direct-call chain / field-by-field comparison / claimed-vs-measured diff / full scan / failure paths / seen-red evidence / tool forensic evidence — "it passed" is backed by evidence.

### 4. Repairs are structured and closed-loop
- Pre-change target map (propagation surface) → post-change diff coverage audit (INCOMPLETE / PLAN_GAP / REVIEW / COVERED);
- Post-change verification chain: incremental build sandbox → output-drift expected-surface verdict → performance baseline regression → functional regression suite → repository-wide scan for similar defects;
- 30-day repair-history deduplication prevents "just fixed, broken again".

### 5. Evidence grading and falsifiable criteria
- The suspect list aggregates call-graph + data-flow + type evidence, separating strong and weak evidence (single-source low-confidence items do not dominate);
- Observable enumeration provides observable values + normal ranges + abnormal shapes for falsifiable verdicts;
- Inferred edges are cross-validated and shape-checked: even model-inferred edges must pass validation before being counted.

### 6. Adaptive expansion: multi-language, cross-repository, multi-workspace
- C/C++ (including macros/assembly), Python, TS/JS, JNI/Rust/Swift/IDL and other cross-language boundaries;
- CMake project-group cross-repository dependencies and propagation; core tools uniformly support the `workspace` parameter (isolating external libraries from the default library).

### 7. Long-running task queue: heavy analysis without truncation
- Long-running tasks enter a unified queue (single-worker FIFO serial), immediately return a task_id, and can be polled and resumed;
- The regression suite runs serially in the same queue, naturally avoiding false failures caused by concurrent index-lock contention.

### 8. Data and write safety
- Pre-write decision for production data (block/allow + backup/isolation advice);
- Post-audit writing + automatic backup + abrupt size-change check; dependency security check (CVE / compatibility / license).

### 9. Ecosystem self-inspection: tool discovery and one-command diagnostics
- Three entry points `tools_recommend` / `diagnose` / `tool_detail` let the Agent "choose the right tool first" before working;
- Call-graph health checks, index-surface audits, and broken-link detection allow the system to inspect its own state.

---

## 9. Appendix: Private-Repository Customization Notes (Optional)

> This section describes evaluation/customization directions only. It is not a public capability of this report or part of the default delivery scope.

M6 is positioned as an "engineering diagnostics layer": its diagnostic targets are the **code repository, build, index, call graph, and test surfaces** themselves. It has two sides:

1. **The 11 items under this report's scope** (Section 5): call-graph health / broken-link detection / index-surface audit / detection-channel query / evidence synthesis / observable enumeration / long-running task queue / workspace daemon / regression-suite entry.
2. **Platform-internal self-observation** (service liveness, thread stacks, logs/metrics/alerts, version activation, pipeline self-checks, etc.) is not in this report's disclosure list, but the same architecture can be customized for a customer's **private repository**. Typical directions:
   - Index-surface audit rules for private repositories (adapted to private directories / build systems / languages);
   - Call-graph broken-link adaptation (private build systems, macro systems, assembly/FFI boundaries);
   - Detection-channel rules (UB / fuzz / race, customized to private-repository characteristics);
   - Regression-suite allowlists and baselines (integrated with private test systems);
   - Long-running task queue and workspace daemon (configured for private-repository scale and collaboration patterns).

**How it is delivered**: first conduct a current-state assessment of the private repository (index coverage / compilation database / test surface / call-graph completeness), then customize as needed. This is project-assessed customization capability, not out-of-the-box functionality.

---

## 10. Notes

- This report is a staged external capability disclosure, with statistics as of December 2026. It covers M3–M6 only and is not a delivery or schedule commitment; tool capabilities are subject to the actual released version.
- The 54 items — M3–M5, the 11 general M6 items, and the 3 entry items — are the staged disclosure list under this report's scope. They do not mean these tools have been released in a repository or are directly downloadable. Platform self-observation diagnostics are outside this list (customizable; see Section 9).