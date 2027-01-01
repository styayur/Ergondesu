# Ergondesu — Agent Engineering Infrastructure

[Genesis 2.0 的接口、迁移与限制](docs/genesis/INTEGRATION.md)

用 Ergondesu 扫描本地项目，预览拟议的修改，再检查结果。内置分析可离线运行。项目由 CodeForge Engine 演进而来，会记录哪些修改获得了授权、哪些已经执行。

命令行工具和模型上下文协议（MCP）服务端分别打包。将 MCP 客户端指向 `ergondesu-mcp` 的绝对路径。语言服务器需另行配置并授权执行。

[下载最新版本](https://github.com/styayur/Ergondesu/releases/latest) · [v2.0.1 发行说明](docs/releases/v2.0.1.md) · [使用指南](docs/README.md) · [English](README.md)

[![CI](https://github.com/styayur/Ergondesu/actions/workflows/ci.yml/badge.svg)](https://github.com/styayur/Ergondesu/actions/workflows/ci.yml)
[![Security](https://github.com/styayur/Ergondesu/actions/workflows/security.yml/badge.svg)](https://github.com/styayur/Ergondesu/actions/workflows/security.yml)

升级前备份 `.codeforge.toml` 和 `.codeforge/`。桌面版请沿用同类安装包，以保留原安装标识。MCP 调用可用 `start_operation: true` 新建工作项，后续预览、应用、验证和导出传回同一 `operation_id`。执行验证并记录回执要同时授权 Execute 和 Write。事务历史含原始源码，分享前先检查导出内容。

## 首次扫描

下载 Windows 或 Linux x86-64 命令行压缩包，对照 `checksums.txt` 核对 SHA-256 并[验证 GitHub 构建来源](docs/releases/v2.0.1.md)，再将 `ergondesu` 解压到 PATH 中的目录。Windows 命令行工具未签名。桌面安装包的发布者签名需单独核验。v2 命令行压缩包只提供新命令名。
桌面版在 Windows 需要 WebView2，Linux 需要 WebKitGTK。可选的[语言工具](docs/ENGINES.md)需另行安装。

在可信仓库中运行以下命令。

```sh
ergondesu --version
ergondesu scan .
ergondesu review . --json
```

对照源码检查 JSON 报告中的发现。需要 SARIF 时可运行 `ergondesu review . --sarif > ergondesu.sarif`。
分享前检查报告中的路径、源码片段和工具输出。

## 从发现问题到修改代码

- 用 `ergondesu refactor .` 预览候选修改，在[应用事务](docs/transformation-safety.md)前检查差异。
- 先审查项目命令，再运行 `ergondesu verify .`。检查通过仅能证明所测内容。[证据模型](docs/EVIDENCE_MODEL.md)区分跳过的检查、启发式建议和测试结果。
- 在 CI 中使用[基线](docs/baseline.md)前需先审查。[Fleet](docs/FLEET.md) 按仓库独立处理事务，发布到 GitHub 需显式启用 PR 模式。

[上下文和影响分析](docs/source-context.md)采用有范围限制的启发式方法。[外部 SARIF](docs/SARIF.md) 应视为不可信输入。实验性 CodeQL 适配器仍需实测。

## 安全边界

工具发现可能执行版本探测。外部命令使用宿主权限，可以写文件和访问网络，没有操作系统沙箱隔离。无需账户、遥测或托管模型。

写入、验证命令和发布操作需要[宿主授权](docs/genesis/SECURITY_MODEL.md)，工作区策略只能收紧权限。详见[安全指南](docs/SECURITY.md)和[漏洞私密报告方式](SECURITY.md)。

## 开发

在 v2.0.1 源码目录中，可用 Cargo 安装命令行工具，或在本地构建命令行工具和 MCP 服务端。源码构建也提供旧命令名 `codeforge` 和 `codeforge-mcp`。Rust SDK 位于 `crates/ergondesu-sdk`。

```sh
cargo install --locked --path crates/codeforge-cli
# 或将两项工具构建到 target/debug 目录
cargo build --locked -p ergondesu-cli -p ergondesu-mcp
```

参阅[架构](docs/ARCHITECTURE.md)、[开发环境](docs/DEVELOPMENT.md)、[贡献指南](CONTRIBUTING.md)和[变更记录](CHANGELOG.md)。

[Apache-2.0](LICENSE) · [版权声明](NOTICE) · [第三方许可](THIRD_PARTY_LICENSES.md) · [许可历史](docs/LICENSE_HISTORY.md)
