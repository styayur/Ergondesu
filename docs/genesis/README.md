# Ergondesu Genesis 设计与迁移资料

使用 2.0.0 时，先看[安装与版本限制](../releases/v2.0.0.md)、[迁移与授权](INTEGRATION.md)和 [Rust API 兼容说明](PUBLIC_API.md)。[路线图](ROADMAP.md)区分计划目标和交付结果。

这里保留 CodeForge 更名前的 G0 设计、审计结果和后续决策。G0 审计基线为 `9c04c556fea242d70f41719d7bcf816c181525c9`。旧版工具数量、依赖图和文件行号须结合所标版本阅读。

## 1. 这套文档解决什么问题

1. 用源码与测试证据说明基线实现与当时说明的差距。
2. 给出可执行、可审查的**目标架构**（六层单向分层）与**模块映射**。
3. 给出**Agent 接口**（Core API 优先、MCP 为首选外部适配器）的可实现规格。
4. 给出可转化为测试的**安全、验证、证据**模型。
5. 给出 G0–G5 **路线图、迁移计划、验收标准、风险与待决策项**。

## 2. 阅读顺序

| 顺序 | 文档 | 作用 |
|---|---|---|
| 1 | [PRODUCT_POSITIONING.md](PRODUCT_POSITIONING.md) | 定位、职责边界、非目标 |
| 2 | [DEPENDENCY_GRAPH.md](DEPENDENCY_GRAPH.md) | 现状依赖边（实证）、死边与重复边、目标分层约束 |
| 3 | [MODULE_MAP.md](MODULE_MAP.md) | 现状 crate 清单与判定、目标模块映射、拆分依据、废弃/接入决策 |
| 4 | [ARCHITECTURE.md](ARCHITECTURE.md) | 六层架构与每个模块的职责/输入/输出/依赖/生命周期/错误 |
| 5 | [AGENT_INTERFACE.md](AGENT_INTERFACE.md) | 统一信封、权限等级、最初 12 个工具及后增的保留策略工具、CLI/MCP 映射、阻塞缺口 |
| 6 | [PROTOCOL_DESIGN.md](PROTOCOL_DESIGN.md) | MCP 协议事实（2026-07-28）、分层证明、命名与 Schema 约定、决策点 |
| 7 | [SECURITY_MODEL.md](SECURITY_MODEL.md) | 威胁模型、六级权限、路径边界、命令执行、隔离、取消、事务、并发、脱敏、注入 |
| 8 | [VERIFICATION_MODEL.md](VERIFICATION_MODEL.md) | 证据类别、验证器、计划、执行、结果、判定语义 |
| 9 | [EVIDENCE_MODEL.md](EVIDENCE_MODEL.md) | 记录模型、哈希链、来源、关联 ID、脱敏、导出校验 |
| 10 | [MIGRATION_PLAN.md](MIGRATION_PLAN.md) | 阶段化迁移动作、门禁、兼容策略、依赖图门禁 |
| 11 | [ROADMAP.md](ROADMAP.md) | G0–G5 目标/交付物/依赖/技术选择/测试/验收/风险/非目标 |
| 12 | [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md) | G0 十项验收对照、本轮实际执行的验证、交叉一致性检查 |
| 13 | [RISKS.md](RISKS.md) | 风险登记、待用户决策项、未验证假设、风险处置规则 |
| 14 | [MIGRATION_NOTES.md](MIGRATION_NOTES.md) | v1.1.1 到各 Genesis 候选版的行为变化、移除项、数据兼容与发布记录 |

决策记录（ADR）：

- [ADR-0001　产品边界与外部 Agent 的职责](adr/ADR-0001-product-boundary.md)
- [ADR-0002　六层依赖方向与协议版本化](adr/ADR-0002-core-architecture.md)
- [ADR-0003　Core API 与 MCP 适配器](adr/ADR-0003-agent-interface.md)
- [ADR-0004　权限、路径边界、进程取消与事务](adr/ADR-0004-security-model.md)
- [ADR-0005　证据分类、完整性和追踪](adr/ADR-0005-evidence-model.md)
- [ADR-0006　宿主授权与仓库策略的限制范围](adr/ADR-0006-trusted-authorization-sources.md)
- [ADR-0007　标准输入输出的并发调度、帧完整性与请求取消](adr/ADR-0007-stdio-transport-concurrency.md)
- [ADR-0008　从旧版握手到双协议支持，含官方 Rust SDK 的验证范围](adr/ADR-0008-mcp-protocol-version-support.md)
- [ADR-0009　导入解析、包依赖与覆盖率](adr/ADR-0009-dependency-analysis.md)
- [ADR-0010　导出关联账本、内容完整性、来源与签名](adr/ADR-0010-evidence-export-correlation.md)
- [ADR-0011　MCP 独立归档及解压后验证](adr/ADR-0011-mcp-delivery-route.md)
- [ADR-0012　cargo-deny 配置迁移与依赖例外期限](adr/ADR-0012-supply-chain-gate.md)
- [ADR-0013　受控工作区路径和检查后发生变动的风险](adr/ADR-0013-workspace-path-type.md)
- [ADR-0014　子进程执行根的绑定与缺失时的拒绝行为](adr/ADR-0014-spawn-policy-root.md)
- [ADR-0015　Fleet 沙箱与预览内容一致性](adr/ADR-0015-fleet-sandbox-verification.md)
- [ADR-0016　宿主程序名和绝对路径的匹配规则](adr/ADR-0016-program-spelling.md)
- [ADR-0017　候选目录如何继承仓库策略](adr/ADR-0017-repository-policy-inheritance.md)
- [ADR-0018　Git 调用对仓库自定义程序和环境变量的限制](adr/ADR-0018-git-spawn-hardening.md)
- [ADR-0019　本地 Git 写入与远程推送的权限分级](adr/ADR-0019-git-write-path-policy-grading.md)
- [ADR-0020　事务冲突、预览过期与内部错误的区分](adr/ADR-0020-mcp-transaction-error-codes.md)
- [ADR-0021　服务端验收的覆盖范围和外部客户端要求](adr/ADR-0021-server-side-success-flow-acceptance.md)
- [ADR-0022　推送和创建拉取请求前的发布授权](adr/ADR-0022-publish-level-grading.md)
- [ADR-0023　CLI 首批接入 Ctrl+C 的命令与退出码 7](adr/ADR-0023-cli-inflight-cancellation.md)
- [ADR-0024　`require_verification` 对语法验证的约束](adr/ADR-0024-require-verification-contract.md)
- [ADR-0025　SARIF 相对路径的祖先目录检查](adr/ADR-0025-sarif-relative-source-uri-link-ancestor.md)
- [ADR-0026　保留运行时执行根检查的理由](adr/ADR-0026-policy-root-typing.md)
- [ADR-0027　MCP 根目录与 Fleet 配置的信任边界](adr/ADR-0027-root-arg-and-fleet-workspace-root.md)
- [ADR-0028　扩展 CLI 子进程取消范围及其限制](adr/ADR-0028-cancellation-variants-for-remaining-commands.md)
- [ADR-0029　移除未生效的 `allow_review_required` 字段](adr/ADR-0029-allow-review-required-disposition.md)

## 3. 文档约定

- “现状缺口”指 G0 基线。复查结果应注明时间和依据，例如 [安全模型 §3.2](SECURITY_MODEL.md)。没有更新记录的结论不能直接套用到 2.0.0。
- “未验证事项”不计入验收通过项。查阅[风险清单](RISKS.md)中的待决策项时，同时查看后续决策记录。
- 规则编号命名空间：安全 `PB/CE/CN/TX/CM/EV/SR/PI`；验证 `VC/VP/VX/VG/VR`；证据 `ER/EP/EVT`。
- 目标模块名在全部文档中保持一致（见 ACCEPTANCE_CRITERIA §4）。

## 4. 与既有 `docs/` 的关系

[文档索引](../README.md)面向使用者和维护者。G0 审计当时没有改动原有说明，差异记录在[风险清单](RISKS.md) R-15。这些历史资料不引入新的拉取请求、主线或发行检查。

## 5. G0 本地验证记录

| 项 | 状态 |
|---|---|
| `cargo fmt --all -- --check` | exit 0 |
| windows-gnu 目标 clippy（排除 desktop，`-D warnings`） | exit 0 |
| windows-gnu 目标 test（排除 desktop） | exit 0；84 passed / 0 failed / 1 ignored |
| MSVC 目标（含 desktop） | **未执行（本机无 MSVC 工具链）** |
| 桌面端 `pnpm install` / `pnpm build` | 均 exit 0（详见 [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md) §2.1） |
| `cargo audit` / `gitleaks` / CodeQL | 未执行（属 CI 安全工作流） |

> 以上为本机证据，**不等于 CI 证据**；平台特定用例必须在对应 runner 上执行。
> 本机 `HEAD`（`b52f325`）落后基线 1 个提交；`crates/` 与基线**无差异**，工作流与 `Cargo.lock` 引用已对 `origin/main` 复核，差异与影响见 [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md) §2.2。

## 6. G0 工作范围

- 不重写核心代码、不删除现有模块、不修改公共 API。
- 不修改 Stable Tag 或 Release、不合并 PR、不发布版本。
- 不做大规模依赖升级、不改变许可证。
- 当时尚未开始 G1。后续进展见[阶段交付记录](ROADMAP.md#阶段交付记录)。
