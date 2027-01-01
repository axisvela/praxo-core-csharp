# PRAXO-CORE C# 框架实现（中文）

[English README](README.md)

PRAXO-CORE（praxo-core、praxocore）是一个可嵌入、MIT 许可的 Agent 执行框架，提供工具调用、Policy、人工审批、checkpoint、事件与流式等能力。本仓库是 `C#` 框架实现的镜像/分发仓库，规范源码位于 [axisvela/praxo-core](https://github.com/axisvela/praxo-core)。

## 概览

| 项目 | 值 |
| --- | --- |
| 包名 | `Praxo.Core` |
| 注册表 | [NuGet](https://www.nuget.org/packages/Praxo.Core) |
| 安装 | `dotnet add package Praxo.Core` |
| 当前源码版本 | `0.26.1` |
| 注册表发布 | 已发布 |
| 发布状态 | published 0.26.1 on NuGet; source tag csharp/v0.26.1; portable configuration; Praxo.Core.Kelivela 0.1.0 published |
| 规范源码标签 | [`csharp/v0.26.1`](https://github.com/axisvela/praxo-core/tree/csharp/v0.26.1) |
| 层级 | Core |
| 契约 | `SPEC_VERSION` `0.5.0` |
| 文档 | [中文文档](https://axisvela.github.io/praxo-core/zh-CN/languages/csharp/) / [English](https://axisvela.github.io/praxo-core/languages/csharp/) |
| 许可证 | MIT |

## 快速开始

安装命令：

```bash
dotnet add package Praxo.Core
```

更多安装、构建和验证命令见[中文语言文档](https://axisvela.github.io/praxo-core/zh-CN/languages/csharp/)与英文 [`language/csharp/README.md`](https://github.com/axisvela/praxo-core/blob/main/language/csharp/README.md)。

## 能力范围

| 能力 | 状态 | 说明 |
| --- | --- | --- |
| OpenAI-compatible model | native | `Praxo.Core.OpenAiCompatible`; 16 MiB success responses, 64 KiB bounded error diagnostics |
| Anthropic model | native | `Praxo.Core.AnthropicModel`; SSE streaming reassembly |
| Gemini model | native | `Praxo.Core.GeminiModel`; SSE streaming |
| MCP client | native | `Praxo.Core.Adapters.McpClient`; stdio, plus `McpStreamableHttpTransport` for Streamable HTTP 2025-03-26 |
| Harmovela sink | native | `Praxo.Core.HarmovelaSink` |
| OpenTelemetry sink | native (transport seam) | `Praxo.Core.OtelSink` and `OtelMetrics`; caller supplies OTLP/HTTP transport |
| Subagent delegation | native (governed) | `Praxo.Core.Delegation.GovernedDelegation04`; shared request/result/task DTOs; legacy `SubagentManager` removed |
| Retriever | native | `Praxo.Core.Retriever.Document` and `Retriever` |

## 示例与教程

- [示例目录](language/csharp/examples)
- [场景教程](language/csharp/Tutorial)
- [参考应用](language/csharp/application)
- [教程计划（中文）](https://axisvela.github.io/praxo-core/zh-CN/getting-started/tutorial-plan/)
- [100 个候选 Agent 场景（中文）](https://axisvela.github.io/praxo-core/zh-CN/getting-started/agent-scenarios/)
- [教程目录（中文）](https://axisvela.github.io/praxo-core/zh-CN/getting-started/tutorial-catalog/)

## 边界与限制

参考应用源码不等于端到端应用组合验收；请按各 README 声明的范围和证据理解。PRAXO-CORE 不是托管模型、工作流引擎、身份提供商或安全控制器，不能据此推断 exactly-once 执行、完整沙箱隔离、生产安全认证、真实 Provider 行为或物理安全。

## 社区与链接

- X: <https://x.com/axisvela>
- 微博: <https://weibo.com/u/1936025761>
- LinkedIn: <https://www.linkedin.com/company/axisvela/>
- Facebook: <https://www.facebook.com/profile.php?id=61596905732406>
- YouTube: <https://www.youtube.com/@axisvela>
- Discord: <https://discord.com/channels/1575163993767809064/1575164343148875977>
- GitHub Discussions: <https://github.com/axisvela/praxo-core/discussions>
- GitHub Issues: <https://github.com/axisvela/praxo-core/issues>
- 文档: <https://axisvela.github.io/praxo-core/>
- 中文文档: <https://axisvela.github.io/praxo-core/zh-CN/>
- Architect: <https://axisvela.architect.pub>

## 仓库布局

- `language/csharp/`：实现源码、测试、API 快照和示例
- `spec/`：共享契约、向量和 parity 清单
- `LICENSE`：MIT 许可证

## 规范源码与镜像说明

- 规范源码：https://github.com/axisvela/praxo-core/tree/main/language/csharp
- 镜像仓库：https://github.com/axisvela/praxo-core-csharp
- 发布索引：https://axisvela.github.io/praxo-core/languages/registry-status/

本仓库是规范 C# 源码的发现镜像。monorepo 仍是真源和发布工作流来源；本仓库 `main` 跟踪当前源码而非发布快照，源码标签指向规范 monorepo，同步分支不会发布镜像标签或注册表包。

MIT 许可证。
