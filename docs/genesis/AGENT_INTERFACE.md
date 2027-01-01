# Agent 接口设计（AGENT_INTERFACE）

> 这里保留 G0 的接口设计和后续实现记录。使用 Ergondesu 2.0.0 时，请先看 §6 的启动配置和[跨调用工作项](INTEGRATION.md#跨调用工作项)。早期方案中的时限、证据和字段并非全部实现。
> 审计基线：远端 `main` @ `9c04c556fea242d70f41719d7bcf816c181525c9`。

## 1. G0 设计规则

1. **无隐式会话**：每个工具调用自包含。工作区通过 `root`（绝对路径）传入；跨调用状态只用显式句柄（`transaction_id`、`task_id`、`evidence_id`）。
2. **先权限后副作用**：权限判定失败必须在任何写盘/进程启动之前返回。
3. **能力边界必须随结果返回**：每个结果携带 `capability`（证据类别 + 已知限制），禁止把启发式结果表述为语义事实。
4. **缺失即显式**：工具不可用、工具链缺失、解析失败必须返回 `unavailable`/`failed`，禁止静默成功。
5. **证据必达**：任何产生副作用或执行外部命令的调用必须返回 `evidence[]`。
6. **截断必报**：任何上限（条数、深度、字节、时长）触发时必须 `truncated: true` 并在 `warnings` 说明。

## 2. 权限等级

| 等级 | 含义 | 默认 |
|---|---|---|
| `Read` | 只读工作区内容与元数据 | 允许 |
| `Analyze` | 只读分析，可能消耗较多资源；不执行项目命令 | 允许 |
| `Prepare` | 生成补丁/计划/草稿，**不写盘** | 允许 |
| `Write` | 修改工作区文件（必须经事务） | **默认拒绝** |
| `Execute` | 启动外部进程（编译器、测试、格式化器、linter） | **默认拒绝** |
| `Publish` | 产生工作区外可见的副作用（git push、PR、导出到外部路径、网络） | **默认拒绝** |

2.0.0 的授权来自可信宿主，仓库策略只能收紧限制。见[授权来源决策](adr/ADR-0006-trusted-authorization-sources.md)。不要假设工具会在缺少授权时发起交互审批。

## 3. 统一信封

### 3.1 成功结果

```json
{
  "schema_version": "1",
  "request_id": "0f1c…",
  "tool": "code_search",
  "ok": true,
  "data": {"matches": [], "truncated": false},
  "capability": {
    "level": "text",
    "limits": ["仅文本层面；不解析语法、不做跨语言等价"]
  },
  "warnings": [],
  "truncated": false,
  "evidence": [{"evidence_id": "e-1", "kind": "search"}]
}
```

### 3.2 错误信封

```json
{
  "schema_version": "1",
  "request_id": "0f1c…",
  "tool": "change_apply",
  "ok": false,
  "error": {
    "code": "CF_PATH_ESCAPE",
    "kind": "denied",
    "message": "目标路径解析后位于工作区之外",
    "retryable": false,
    "details": { "requested": "…", "resolved": "…" }
  }
}
```

`kind` 取值：`invalid_input` | `denied` | `unavailable` | `timeout` | `cancelled` | `conflict` | `not_found` | `internal`。

### 3.3 错误码命名空间

| 前缀 | 领域 |
|---|---|
| `CF_PATH_*` | 路径边界、符号链接、规范化 |
| `CF_POLICY_*` | 权限、审批、命令策略 |
| `CF_WORKSPACE_*` | 工作区发现、枚举、句柄 |
| `CF_ANALYSIS_*` | 解析、语义、图、诊断 |
| `CF_CHANGE_*` | 预览、事务、冲突 |
| `CF_VERIFY_*` | 验证计划与执行 |
| `CF_EVIDENCE_*` | 证据读写与完整性 |

2.0.0 的现代请求若指定未知工具或提供非对象参数，会收到 JSON-RPC 错误 `-32602`。已知工具的参数不符合输入模式时，检查 `isError: true` 和 `CF_INVALID_ARGUMENTS`。工具执行失败也通过 `isError` 返回，调用方应读取具体错误码再决定是否重试。

### 3.4 G0 通用输入字段

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `root` | string | 是 | 工作区根目录绝对路径；每次调用重新校验边界 |
| `deadline_ms` | integer | 否 | 调用方期望时限；服务端取 `min(默认, deadline)` |
| `max_*` | integer | 否 | 各工具的资源上限，触发即 `truncated` |

### 3.5 超时与取消

- 取消：MCP `notifications/cancelled` / Rust API `CancellationToken`。**MCP 侧已实现**：令牌贯穿 protocol/verification/transform，且 stdio 传输改为并发调度后，取消通知在请求执行期间真实可达（不再排在其后），真实子进程验收见 [ADR-0007](adr/ADR-0007-stdio-transport-concurrency.md)。CLI 的 Ctrl+C 处理范围见 [ADR-0023](adr/ADR-0023-cli-inflight-cancellation.md) 和 [ADR-0028](adr/ADR-0028-cancellation-variants-for-remaining-commands.md)。
- G0 超时目标：每个工具有默认值与硬上限；超时返回 `kind: "timeout"`，且必须清理子进程树。
- G0 进度目标：长任务（`diagnostics_run`、`impact_analyze`、`verification_run`）必须支持 `progressToken`。

## 4. 最初的 12 个工具与后续扩展

> §4.1–§4.12 按 G0 顺序列出初始方案及部分修订，§4.13 记录后加的工具。接入时读取 `tools/list` 返回的 JSON Schema 2020-12，参见[工具注册表](../../crates/codeforge-mcp/src/registry.rs)和[执行逻辑](../../crates/codeforge-mcp/src/tools.rs)。不要向所有工具传入 `deadline_ms`。该字段未列入 2.0.0 输入模式。
>
> **输入说明应足够完整**：`tools/list` 里每个工具的 `inputSchema` 是客户端唯一能看到的契约，因此其中**不允许出现空 schema 对象**（`{}`）。空对象在 JSON Schema 下合法，却不对客户端传达任何字段，真实 Agent 只能靠猜判别符：对 Codex CLI 0.174.0 实测一次 `change_preview` 调用花了 20 次被拒的 `source.kind` 猜测才命中，因为 `source` 当时只声明为 `{}`。该约束由 `registry::tests::no_advertised_property_is_an_empty_schema` 验证。已修正的三处是 `change_preview.source`（`rule_fix` / `edits` 两个变体）、`change_apply.patch`、`evidence_export.destination`（`inline` / `path`）。

### 4.1 `project_inspect`

- **用途**：返回项目模型：VCS 状态、语言分布、构建系统、入口、测试布局、配置、工具链可用性、能力矩阵。
- **权限**：`Read`
- **输入**：`{ root, operation_id?, start_operation?, include?: ["vcs","languages","build","entrypoints","tests","config","toolchain"], max_files? }`
- **输出**：`{ root_canonical, snapshot_id, vcs?: {branch, head, dirty, changed_files}, languages: [{language, files, bytes}], build_systems: [{kind, path, provenance}], entrypoints: [...], test_layout: {...}, config_files: [...], toolchain: [{name, available, version?, provenance}], capabilities: {tool: available|unavailable, reason} }`
- **错误**：`CF_WORKSPACE_NOT_FOUND`、`CF_PATH_ESCAPE`、`CF_WORKSPACE_TOO_LARGE`
- **超时/取消**：默认 30s；文件遍历可取消。
- **证据**：`enumeration`（文件数、忽略规则、清单哈希）。
- **能力边界**：工具链可用性仅来自本地探测（PATH / 本地目录），**不执行项目命令**；语言识别基于扩展名与内容启发式。

### 4.2 `project_map`

- **用途**：模块/包结构与模块间关系。
- **权限**：`Read`
- **输入**：`{ root, depth?, max_nodes? }`
- **输出**：`{ modules: [{id, path, kind, files, provenance}], edges: [{from, to, kind, provenance}], unresolved: [{from, specifier, line, reason, candidates}], coverage: {files_scanned, declarations_found, resolved, ambiguous, unresolved, manifest_dependencies, unsupported_files, by_language}, limits: [...], partial, truncated }`
- **错误**：`CF_WORKSPACE_NOT_FOUND`、`CF_PATH_ESCAPE`、`CF_WORKSPACE_TOO_LARGE`（不再返回 `CF_ANALYSIS_UNAVAILABLE`：依赖解析已实现，见 [ADR-0009](adr/ADR-0009-dependency-analysis.md)）
- **证据**：`graph_build`（带哈希：扫描/解析/边/模块计数）。
- **能力边界**：模块边界是**一级目录启发式**，`provenance: "heuristic"`；模块间边来自语法解析的 `import` 声明并聚合到模块粒度，**唯一命中才成边**，多义记 `ambiguous`、零命中记 `unresolved{reason}`，绝不用目录名近似匹配包名。`CF_NO_IMPORT_RESOLUTION` 是**条件性**告警：只在支持语言中确实没有任何导入声明时发出，含义是「没有声明」而非「解析缺失」。存在不支持语言时改发 `CF_ANALYSIS_UNSUPPORTED_LANGUAGE` 并计入 `coverage.unsupported_files`，不静默读作「无依赖」。清单包依赖不进入模块边，见 §4.5。`capability.level` 为 `heuristic`，**永不** `semantic`。

### 4.3 `code_search`

- **用途**：文本/正则检索（确定性、无语义）。
- **权限**：`Read`
- **输入**：`{ root, query, mode?: "literal"|"regex", languages?, include_paths?, exclude_paths?, context_lines?, max_results? }`
- **输出**：`{ matches: [{path, line, column, snippet}], truncated }`
- **错误**：`CF_ANALYSIS_INVALID_QUERY`、`CF_WORKSPACE_*`
- **证据**：`search`（匹配结果见 `data.matches`）。
- **能力边界**：仅文本层面；不解析语法、不跨语言等价；不提供结构化搜索（未实现则不暴露该模式）。

### 4.4 `symbol_lookup`

2.0.0 的 `symbol_lookup`、`dependency_trace` 和 `impact_analyze` 均可另传 `semantic: {path, line, character}`。行和 UTF-16 列从零开始。该请求可能启动语言服务器，需要宿主配置与 Execute 权限。只有 `data.semantic` 中明确标出的结果可以作为语言服务器证据，其他分析仍有下述限制。详见[语义查询](INTEGRATION.md#mcp-与语义查询)。

- **用途**：按名称查找定义位置。
- **权限**：`Read`
- **输入**：`{ root, name, exact?: bool, semantic?, languages?, max_results? }`
- **输出**：`{ symbols: [{name, kind, path, range, provenance: "heuristic"|"lsp"|"compiler", ambiguous_with?: [...]}], truncated }`
- **错误**：`CF_ANALYSIS_UNAVAILABLE`、`CF_ANALYSIS_AMBIGUOUS`
- **证据**：`symbol_index`（索引规模、来源）。
- **能力边界（关键）**：现状仅识别 5 类语法节点（`crates/codeforge-engines/src/context.rs:91-98`），查找为子串匹配（`crates/codeforge-core/src/context.rs:172`），Dart/PowerShell 可能返回 0 符号。**必须**在 `capability.limits` 中声明，不得让 Agent 误判为“无此符号”。同文件的导入声明提取（`SyntaxImport`）只服务 §4.2/§4.5 的依赖图，**不**为 `symbol_lookup` 提供额外精度。

### 4.5 `dependency_trace`

- **用途**：追踪依赖/被依赖关系。
- **权限**：`Analyze`（默认只读分析）。可选 `semantic` 查询另需执行授权。
- **输入**：`{ root, from: {path} | {module}, semantic?, direction?: "outbound"|"inbound"|"both", depth?, edge_kinds?: ["import","manifest_dependency"], max_nodes? }`
- **输出**：`{ edges: [{from, to, kind, provenance, specifier, line}], unresolved: [{from, specifier, line, reason, candidates}], coverage: {...}, limits: [...], partial, truncated }`
- **错误**：`CF_ANALYSIS_INVALID_QUERY`（`from` 既无 `path` 也无 `module`，例如只给符号名——符号名不是依赖选择子）、`CF_PATH_ESCAPE`（选择子为绝对路径或含 `..`）、`CF_INVALID_INPUT`（未知 `direction` / `edge_kinds`）、`CF_WORKSPACE_*`。**不再返回 `CF_ANALYSIS_UNAVAILABLE`**：导入解析已实现，见 [ADR-0009](adr/ADR-0009-dependency-analysis.md)。
- **证据**：`graph_build`（带哈希：扫描/解析/未解析/边计数）。
- **能力边界（关键）**：
  - 两层边不得互相冒充：`import` 的 `to` 是工作区内真实文件（Go 为**包目录**而非文件），`manifest_dependency` 的 `to` 是清单自述的**包名**，永不指向文件。
  - 名称匹配的符号调用边**不在本图内**（`DependencyEdge` 无法承载多义标记），由 §4.6 `impact_analyze` 消费，其 `heuristic` 标注不变；`edge_kinds` 拒绝 `"semantic"` 与 `"symbol_reference"`。
  - 支持语言首批为 Rust、Python、JavaScript、TypeScript、Go、Java、C。Dart、PowerShell 与非代码语言计入 `coverage.unsupported_files` 并触发 `CF_ANALYSIS_UNSUPPORTED_LANGUAGE`，**不静默产出空结果**。
  - 裸说明符（`serde`、`lodash`、`fmt`、`os.path`）记 `reason: "external_package"`，**禁止**按目录名近似匹配到工作区文件。
  - 相对说明符（`./`、`../`、`crate::`、`self::`、`super::`、Python `.`/`..`）只在工作区内解析；超出 `root` 即丢弃并记 `not_in_workspace`，不缩短为根内路径，也不越界读取。
  - `coverage` 是**全仓扫描计数**，不是选择子范围内的计数；`limits` 逐条列出未覆盖机制（tsconfig `paths`、条件导出、`__init__.py` 再导出链、宏与构建期生成代码、多 crate workspace、Java/C 单根布局假设等）。
  - `capability.level` 为 `syntax`，**永不** `semantic`；多义声明不择一，记 `ambiguous` 并附候选列表。

### 4.6 `impact_analyze`

- **用途**：变更影响面（反向可达）。
- **权限**：`Analyze`
- **输入**：`{ root, targets: [{path|symbol}], semantic?, depth?, include_tests?, max_nodes? }`
- **输出**：`{ impacted: [{id, path, reason, provenance, confidence}], ambiguous_edges: [...], truncated }`
- **错误**：`CF_ANALYSIS_AMBIGUOUS`、`CF_ANALYSIS_TOO_LARGE`
- **证据**：`graph_build`（深度、节点数、截断）。
- **能力边界**：现状按**符号名精确字符串**建边（`crates/codeforge-core/src/context.rs:129-151`），同名多目标标 `ambiguous`；深度上限 32（`:224-274`）。结果必须标注 `heuristic`，不得作为“语义影响”的证据。

### 4.7 `diagnostics_run`

- **用途**：运行内置规则与（可选）外部分析器。
- **权限**：内置分析使用 `Analyze`。设置 `include_external: true` 后，入口先检查 `Execute`。启用 Ruff 或 Clippy 时，核心还会检查 `Analyze` 对程序的限制，启动前再按 `Execute` 核对程序和仓库策略。
- **输入**：`{ root, engines?: ["builtin", "ruff", "clippy", …], include_external?, languages?, paths?, max_findings? }`
- **输出**：`{ findings: [{rule_id, severity, confidence, category, path, range, message, explanation, fix?: {available, safe_flag, requires_approval}, engine, provenance}], engines_used, coverage, partial, truncated }`
- **拒绝与失败**：入口缺少执行授权时返回 `CF_POLICY_DENIED`。具体程序被拒绝时，工具调用仍可能成功。检查 `coverage.external_runs` 中的 `reason`（例如 `denied`）和 `partial`。
- **超时与取消**：每批 Ruff 最长 120 秒，Clippy 最长 300 秒。它们是单次外部执行的上限。内置分析的取消限制见[安全模型](SECURITY_MODEL.md#6-取消)。
- **证据**：2.0.0 返回 `diagnostics` 摘要。外部分析默认关闭。`engines` 与 `paths` 在分析后筛选诊断结果，不限制程序执行或读取范围。
- **能力边界**：
  - 内置规则为启发式；Dart 和 PowerShell 使用 Tree-sitter 解析，其语言专用检查仍依赖文本匹配。
  - 对于代码文件，内置分析最多保留前 250 条发现。`truncated` 表示筛选后的诊断超过 `max_findings`，不反映上述单文件上限。
  - G0 反例：当时 `GO-PERFORMANCE-001` 会整段替换父节点并标 `safe: true`（`builtin.rs:880-901`），`strings.Index(s, sub) >= 0x10` 会被误改写。**Agent 不得依据 `safe` 自动应用**。
  - G0 基线的规则 ID 与 `docs/rule-ids.md` 不一致（20+ 未登记）→ `rule_id` 稳定性未验证。

### 4.8 `change_preview`

- **用途**：生成补丁预览，**不写盘**。
- **权限**：`Prepare`
- **输入**：`{ root, operation_id?, start_operation?, source: {kind: "rule_fix", rule_id, path, fix_index} | {kind: "edits", edits: [{path, start_byte?, end_byte?, replacement}]}, max_diff_bytes? }`
- **输出**：`{ preview_id, patch: unified diff, files: [{path, before_hash, after_hash, bytes}], risk: "review_required", requires_approval: true, reasons: [...] }`
- **错误**：`CF_CHANGE_AMBIGUOUS_SELECTOR`、`CF_PATH_ESCAPE`、`CF_SYMLINK_ESCAPE`、`CF_CHANGE_NOT_APPLICABLE`
- **证据**：`preview`（输入、补丁哈希、文件哈希）。
- **能力边界**：显式编辑使用字节偏移。同时省略两个偏移将替换整个文件。服务始终提示人工复核，风险提示不构成安全保证。未提交的预览最多缓存 5 分钟，进程重启后需重新预览。展示补丁可能已脱敏。

### 4.9 `change_apply`

- **用途**：在事务内应用变更。
- **权限**：`Write`
- **输入**：`{ root, operation_id?, preview_id, require_verification?: ["syntax"] }`。2.0.0 实际要求 `preview_id`。虽然注册表列出 `patch` 和 `expected_before_hashes`，单独传补丁不能代替预览，执行器也不独立比对调用方传入的哈希数组。它依据服务端保存的预览和原文件摘要检查内容。语法检查始终执行，不能通过该字段要求运行测试。
- **输出**：`{ transaction_id, applied: [{path, before_hash, after_hash}], ... }`。在同一工作项中重试已提交的预览时，`replayed: true` 表示返回原有回执。
- **错误**：`CF_CHANGE_STALE_PREVIEW`、`CF_CHANGE_UNDO_CONFLICT`、`CF_PATH_ESCAPE`、`CF_SYMLINK_ESCAPE`、`CF_POLICY_DENIED`、`CF_VERIFY_REJECTED`
- **证据**：`transaction`（补丁、哈希、审批来源）+ 验证证据。
- **G0 审计发现**（以下是历史阻塞项，现行事务和撤销限制见[事务恢复](INTEGRATION.md#事务恢复)）：
  - 当时写入非原子（`crates/codeforge-transform/src/lib.rs:208,238`），无 fsync、无锁。
  - `undo` 路径**无边界校验**（`:229,237`），历史文件被篡改可导致越界写入。
  - `resolve_and_validate` 只规范化父目录（`:284-301`），末段符号链接可逃逸。
  - 历史文件明文保存完整源码且无完整性哈希。

### 4.10 `verification_plan`

- **用途**：给出可执行验证计划（不执行）。
- **权限**：`Read`（读取配置与探测工具）；若探测需执行 `--version` 则为 `Execute`
- **输入**：`{ root, full?, start_operation?, operation_id? }`
- **输出**：`{ plan_id, plan_hash, slots, checks: [{id, kind: "syntax"|"typecheck"|"build"|"test"|"lint"|"benchmark"|"differential"|"equivalence", command: {program, args, cwd}, required: bool, available: bool, reason?, expected_evidence: "compiler_verified"|"test_verified"|…}] }`
- **错误**：`CF_VERIFY_NO_CONFIG`、`CF_WORKSPACE_*`
- **证据**：`plan`（来源配置路径、探测结果）。
- **能力边界**：计划来自 `.codeforge.toml` 与语言启发式（现状 9 语言启发式在 `crates/codeforge-core/src/lib.rs:719-910`）；**不得**声称编译器/测试存在，除非探测成功。

### 4.11 `verification_run`

- **用途**：执行验证计划。
- **权限**：入口过 `Execute` 等级闸门（`CF_POLICY_DENIED`）；每条命令 spawn 前再按具体程序过允许列表与仓库收窄（`CF_POLICY_COMMAND_DENIED`）
- **输入**：`{ root, full?, plan_hash?, timeout_ms?, operation_id? }`。传入 `operation_id` 时需要同一工作项签发的 `plan_hash`，保持 `full` 一致，并另授 Write 以写入执行回执。`plan_id` 不能代替 `plan_hash`。
- **输出**：`{ results: [{id, kind, status: "passed"|"failed"|"unavailable"|"skipped"|"not_run"|"timeout"|"cancelled", evidence_category, exit_code?, duration_ms, output_hash, truncated, message}], summary: {passed, failed, unavailable, skipped, not_run} }`
- **错误**：`CF_POLICY_DENIED`、`CF_POLICY_COMMAND_DENIED`、`CF_VERIFY_PLAN_MISMATCH`、`CF_VERIFY_TIMEOUT`、`CF_VERIFY_CANCELLED`、`CF_VERIFY_UNAVAILABLE`
- **证据**：每个检查一条 `external_command` 证据（结构化退出码、工具版本、cwd、env 摘要、输出哈希、耗时）。
- **能力边界（关键）**：
  - 超时与取消走 `kill_tree`/进程组终止路径（`crates/codeforge-verification/src/lib.rs`）；Windows 与 Linux 的实际残留率仍需在各自 runner 验证。
  - `skipped`/`not_run`/`unavailable` 不计为通过；验收以退出码与原因令牌绑定判定。
  - 证据类别必须逐项标注，不得合并为单一等级（见 [EVIDENCE_MODEL.md](EVIDENCE_MODEL.md)）。

### 4.12 `evidence_export`

- **用途**：导出证据包。
- **权限**：内联结果需要 Read。写到工作区内的 `.codeforge/evidence/` 需要 Write。不能指定任意目录。
- **输入**：`{ root, operation_id?, correlation?, format?: "json"|"sarif"|"markdown", destination?: {kind: "inline"|"path"}, mode?: "share", expires_at?, max_retained_bytes? }`。后两项仅供路径导出使用。
- **输出**：`{ bundle: {...} | path, hashes: [{artifact, sha256}], redaction: {applied: bool, rules: [...]}, integrity: "verified"|"unverified" }`
- **错误**：`CF_EVIDENCE_NOT_FOUND`、`CF_PATH_ESCAPE`、`CF_POLICY_PUBLISH_DENIED`
- **证据**：导出自指记录（导出时间、选择器、产物哈希）。
- **可选分享模式**：`{ root, mode: "share" }` 仅返回内联 JSON。只分享 `data.share_summary`，不要分享原始 MCP 交互；字段省略不等于凭据扫描。实际导出与账本契约见 [ADR-0010](adr/ADR-0010-evidence-export-correlation.md#可选分享摘要)。
- **G0 历史边界**：当时 `EvidenceBundle` 无哈希/签名、全仓无哈希链；不表示当前导出没有链。实际 `content_integrity`、来源与签名分开，原 `integrity` 兼容字段仍为 `unverified`。
- **持久到期**：path bundle 可选 `expires_at`（严格 RFC3339 的绝对未来时刻），追加绑定清单完整摘要的规则，不变更 manifest schema 2；规则不是删除授权。share/inline 不接受该参数。

### 4.13 `evidence_retention`（2.0.0 提供，rc.5 不含）

- **输入/权限**：`{root, action:"status"}` 需要 Read；`{root, action:"cleanup", authorize_cleanup:true}` 另需宿主 Write，未授权不写入。本版共 13 个工具。
- **行为**：规则重启后有效；只删除本 evidence store 中没有有效/无期限引用的可归属到期工件；先写持久意图、后删除、再追加完成记录。清单、规则、处置历史与未知对象不删除。
- **输出**：status 分别给出 `reference_status` 与 `artifact_status`；cleanup 记录实际释放/占用、完成意图与跳过项，跳过损坏/缺失不称完成。失败返回可重试错误，新进程可恢复；未完成意图阻止同工件重新发布。
- **边界**：共享工作区锁保护在飞发布；回拨拒绝清理，冻结时钟可重复操作；已清理旧引用不因相同字节重建而改变，也不升级完整性/来源/签名。参见 [PUBLIC_API](PUBLIC_API.md#mcp-持久证据保留与协议选择) 与 [EVIDENCE_MODEL §11](EVIDENCE_MODEL.md#11-g4-持久保留到期与可重试清理独立开发增量)。

## 5. 原始方案与 v1.1.1 CLI 的对应关系

| 工具 | CLI 命令（v1.1.1） | 差异 |
|---|---|---|
| `project_inspect` | `scan`、`doctor` | 需结构化 + 能力矩阵 |
| `project_map` | — | 新增 |
| `code_search` | — | 新增（现无检索命令） |
| `symbol_lookup` | `context`（部分） | 现状为子串 + 片段 |
| `dependency_trace` | — | 新增（v1.1.1 无对应命令；MCP 侧语法级导入解析已落地，见 [ADR-0009](adr/ADR-0009-dependency-analysis.md)） |
| `impact_analyze` | `impact` | 需 provenance 与截断标志 |
| `diagnostics_run` | `lint`/`review`/`scan` | 需结构化证据与截断标志 |
| `change_preview` | `refactor`、`apply`（默认预览） | 需显式预览句柄与哈希 |
| `change_apply` | `apply --apply` | 需权限模型与边界修复 |
| `verification_plan` | `verify`（隐式） | 需显式计划与可用性 |
| `verification_run` | `verify`、`benchmark` | 需证据类别与进程清理 |
| `evidence_export` | `ci --sarif`、`fleet` 报告 | 需哈希与完整性声明 |

不纳入首批工具的现有能力：`fleet *`（批量编排，属 CLI/CI 场景）、`import-sarif`、`codeql`、`baseline *`、`undo`、`history`、`beautify`、`optimize`、`stats`。其中 `undo`/`history` 必须在 `change_apply` 之后作为同一事务接口的一部分提供。

## 6. MCP 适配器映射

| 工具 | MCP 工具名 | `annotations`（仅提示，不作为安全依据） |
|---|---|---|
| `project_inspect` | `project_inspect` | `readOnlyHint: true` |
| `project_map` | `project_map` | `readOnlyHint: true` |
| `code_search` | `code_search` | `readOnlyHint: true` |
| `symbol_lookup` | `symbol_lookup` | `readOnlyHint: false`（可请求语言服务） |
| `dependency_trace` | `dependency_trace` | `readOnlyHint: false`（可请求语言服务） |
| `impact_analyze` | `impact_analyze` | `readOnlyHint: false`（可请求语言服务） |
| `diagnostics_run` | `diagnostics_run` | `readOnlyHint: true`（固定提示。外部分析仍需 Execute） |
| `change_preview` | `change_preview` | `readOnlyHint: true` |
| `change_apply` | `change_apply` | `destructiveHint: true`, `idempotentHint: false` |
| `verification_plan` | `verification_plan` | `readOnlyHint: true` |
| `verification_run` | `verification_run` | `openWorldHint: true` |
| `evidence_export` | `evidence_export` | `readOnlyHint: false`（`destination.kind == "path"` 会写 `.codeforge/evidence/`；静态注解不能随调用变化，故恒 false） |
| `evidence_retention` | `evidence_retention` | `readOnlyHint: false`、`destructiveHint: true`；status 只读，cleanup 才可删除工件，仍须服务端按次校验授权 |

工具注解只能帮助客户端展示用途。权限由服务端按每次调用的参数和宿主策略判定。2.0.0 提供 `inputSchema`，未提供 `outputSchema`。

### 6.1 启动路径与客户端配置

从[发行包](../releases/v2.0.0.md)安装时，下载独立的 `ergondesu-mcp` 归档。Windows 选择 ZIP，Linux 选择 tar.gz。核对 SHA-256 和构建来源后，解压并使用可执行文件的绝对路径。rc.4 的六份资产不含 MCP，rc.5 使用旧名称和旧版握手。

从 2.0.0 源码构建时，在仓库根目录运行 `cargo build --release --locked -p ergondesu-mcp`。输出在 `target/release/` 下。开发构建不能替代从发行归档解压后的验证。

2.0.0 的两种标准输入输出（stdio）调用方式共享同一套工具。每条消息独占一行，日志走 `stderr`。以下为发给服务端的请求示例，使用前请替换工作区路径。

**旧协议**使用 `initialize`，服务端回应 `2024-11-05`。客户端确认兼容后，依次通知初始化完成、列出工具并调用。

```jsonl
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"example","version":"1"}}}
{"jsonrpc":"2.0","method":"notifications/initialized"}
{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"project_inspect","arguments":{"root":"C:/path/to/repo"}}}
```

**现代协议**无需 `initialize`。每条请求都带上版本和客户端能力。可以先请求 `server/discover`。

```jsonl
{"jsonrpc":"2.0","id":1,"method":"server/discover","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}
{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}
```

两种协议的工具结果都含 `content` 文本，现代请求还返回 `structuredContent`。取消尚未完成的请求时，发送 `notifications/cancelled`，将 `params.requestId` 设为原 JSON-RPC 请求的 `id`。不要使用 `operation_id` 或结果中的 `request_id`。详见 [ADR-0008](adr/ADR-0008-mcp-protocol-version-support.md)。

以下两个示例中的 `command` 和工作区路径都是占位符。请将 `command` 改为本机可信的 `ergondesu-mcp.exe` 的绝对路径。需要授权时，只填写你打算开放的工作区。

`env` 是**宿主会话级**授权入口：仓库内容不能自提权，仓库 `.codeforge/policy.toml` 只能收紧（[ADR-0006](adr/ADR-0006-trusted-authorization-sources.md)）。

只读示例。先确认宿主没有继承写入、执行或发布授权，也没有加载授予这些权限的策略文件。

```json
{
  "mcpServers": {
    "ergondesu": {
      "command": "C:/path/to/ergondesu-mcp.exe",
      "args": []
    }
  }
}
```

只有在信任工作区和指定程序、确实需要写入与执行时，才参考以下配置。显式限定工作区与程序。授权变量统一使用 `ERGONDESU_` 或旧的 `CODEFORGE_` 前缀，混用会拒绝环境和文件授权。

```json
{
  "mcpServers": {
    "ergondesu": {
      "command": "C:/path/to/ergondesu-mcp.exe",
      "args": [],
      "env": {
        "ERGONDESU_ALLOW_WRITE": "1",
        "ERGONDESU_ALLOW_EXECUTE": "1",
        "ERGONDESU_ALLOW_PROGRAMS": "cargo,python",
        "ERGONDESU_GRANT_WORKSPACES": "C:/path/to/repo"
      }
    }
  }
}
```

配置前检查以下三条[授权规则](../../crates/codeforge-protocol/src/policy.rs)。

- `ERGONDESU_ALLOW_EXECUTE=1` 而**不**给 `ERGONDESU_ALLOW_PROGRAMS` 时，程序允许列表默认为「任意程序」。这不是建议的配置形状。
- `ERGONDESU_GRANT_WORKSPACES` 为空时，grant 绑定到「本宿主会话打开的任意工作区」。要让授权只作用于一个仓库，必须显式列出该路径。
- 只有 `1`/`true`/`yes`（大小写不敏感、去空白）算真，其余一律为假，故 `"0"`、`"false"` 与不设三者等价。

## 7. G0 阻塞项与早期修复记录

此表保留当时的源码位置和修复过程。后续状态见[验收矩阵](ACCEPTANCE_MATRIX.md)。

| 工具 | 阻塞项 | 证据 |
|---|---|---|
| `change_apply` | 写入非原子、undo 无边界校验、符号链接逃逸 | `transform/src/lib.rs:208,229,237,284-301` |
| `verification_run` | 只杀直接子进程；`accepted()` 把 skipped 视为通过 | `verification/src/lib.rs:219`；`protocol/src/lib.rs:882-887` |
| 全部工具 | 后续已修复：取消令牌接入 `codeforge-protocol::CancellationToken`，贯穿 protocol/verification/transform/MCP；`codeforge-scheduler` 当时曾删除，随后为兼容性恢复，见 [公共 API](PUBLIC_API.md)（`b6d485f`/`2412483`/`32f337d`/`c79a3c5`）。stdio 传输改为并发调度 + 在飞取消（[ADR-0007](adr/ADR-0007-stdio-transport-concurrency.md)），长任务执行期间取消真实可达 | 见 ACCEPTANCE_MATRIX CN-01…CN-04 |
| CLI 交互 | G0 时未接入中断信号，后续已支持 Ctrl+C，不能据此推断 SIGTERM 行为 | [CLI 取消范围](adr/ADR-0028-cancellation-variants-for-remaining-commands.md) |
| 全部工具 | 统一错误信封缺失；CLI 退出码由错误文案子串决定 | `cli/src/main.rs:484-499` |
| `evidence_export` | 无哈希、无结构化退出码、无工具版本 | `protocol/src/lib.rs:806-814,1335-1355` |
| `diagnostics_run` | 外部引擎失败被静默吞掉 | `core/src/lib.rs:679,710` |
| `dependency_trace` | 后续已修复：导入声明解析落地（Rust/Python/JavaScript/TypeScript/Go/Java/C），`import` 与 `manifest_dependency` 两层边、唯一命中才成边、覆盖率与 10 条限制随结果返回；Dart/PowerShell 与非代码语言计入 `coverage.unsupported_files` 而非静默为空 | [ADR-0009](adr/ADR-0009-dependency-analysis.md)；`core/src/dependencies.rs`、`engines/src/context.rs` |
| `symbol_lookup` | 覆盖 5 类节点、子串匹配、Dart/PowerShell 可能为 0 | `engines/src/context.rs:91-98`；`core/src/context.rs:172` |

## 8. 早期未验证事项

- 输入 Schema 已按工具手写并随 `tools/list` 广告（`registry.rs::tool_definitions`），但**未做往返校验**：没有客户端把广告 Schema 与真实调用做对照测试，也没有 Schema 与解析代码的一致性测试（`source.kind` 的判别符在 `tools.rs::change_preview` 与 Schema 里各写一份）。
- 未验证 MCP 客户端对 12 个工具的 `outputSchema` 校验行为。
- 未验证 MRTR 审批流在主流宿主上的可用性。
- 未验证 `deadline_ms` 与 MCP 客户端超时的交互。
