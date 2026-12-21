# github/copilot-language-server-release

⭐ 298 · MIT · 推送 2026-12-18 · [GitHub](https://github.com/github/copilot-language-server-release) · [官网](https://www.npmjs.com/package/@github/copilot-language-server) · 组织维护

**让任意编辑器经 LSP 接入 GitHub Copilot 的语言服务器**

GitHub 官方发布的 Copilot 语言服务器：通过 Language Server Protocol（JSON-RPC 2.0 over stdio 或 Node IPC）使任意编辑器或 IDE 集成 GitHub Copilot，需 GitHub Copilot 账号认证（signIn/signOut 流程）。提供内联补全（textDocument/inlineCompletion）、下一编辑建议（copilotInlineEdit）、统一建议接口（copilotSuggest）、状态通知与配置管理，另支持 Agent Client Protocol（ACP）对接 JetBrains Air、JetBrains AI Assistant、Zed 等客户端。经 npm 分发，含各平台二进制包，也可用 Node.js 20.8+ 运行。README 明确用途是收集反馈（Feedback）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 LSP（JSON-RPC 2.0）使任意编辑器/IDE 接入 GitHub Copilot
- 支持内联补全、下一编辑建议与统一建议等自定义 LSP 方法
- 支持 ACP 模式，对接 JetBrains Air、JetBrains AI Assistant、Zed 等客户端
- npm 分发并提供各平台预编译二进制包

## 适用场景

- 为自己的编辑器/IDE 集成 GitHub Copilot 补全功能
- 在支持 ACP 的客户端中注册 Copilot 为自定义 agent
- 实现 LSP 客户端时对接 Copilot 的补全与建议协议

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: The Copilot Language Server enables any editor or IDE to integrate with GitHub
> L4: Copilot via the language server protocol.
> L97: The Language Server Protocol (LSP) is used to communicate with

## 星数曲线

```mermaid
xychart-beta
    title "github/copilot-language-server-release 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-05", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 294 --> 299
    line [295, 296, 297, 296, 297, 298, 298]
```

2026-11-22 295 → 2026-12-21 298（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `876daa289f6b` · [字段定义](../../DATASET.md)*
