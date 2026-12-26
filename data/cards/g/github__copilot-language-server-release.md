# github/copilot-language-server-release

⭐ 298 · MIT · 推送 2026-12-23 · [GitHub](https://github.com/github/copilot-language-server-release) · [官网](https://www.npmjs.com/package/@github/copilot-language-server) · 组织维护

**让任意编辑器/IDE 通过 LSP 接入 GitHub Copilot 的语言服务器**

GitHub 官方发布的 Copilot Language Server，通过 LSP 协议使任何编辑器或 IDE 集成 GitHub Copilot 代码补全。npm 分发并提供平台专属二进制包，支持 stdio 与 Node IPC 通信；同时支持 Agent Client Protocol，可接入 JetBrains Air、JetBrains AI Assistant、Zed 等 ACP 客户端。README 定义了初始化、配置管理、文档同步、认证（signIn/signOut 设备码流程）、内联补全（ghost text）、Next Edit Suggestions、统一建议（copilotSuggest）等协议细节，含自定义扩展消息与补全接受遥测上报约定。需要 GitHub Copilot 账号认证。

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

- 通过 LSP 协议使任意编辑器/IDE 接入 GitHub Copilot
- 支持 Agent Client Protocol (ACP)，兼容 JetBrains Air、Zed 等客户端
- npm 分发 + 平台专属二进制包 + Node.js 20.8+ 运行方式
- 提供内联补全、Next Edit Suggestions 与统一建议等自定义 LSP 方法

## 适用场景

- 为自研编辑器或 IDE 集成 Copilot 代码补全
- 在 ACP 兼容客户端中注册 Copilot 作为自定义 agent
- 将语言服务器重新打包进其他分发渠道

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: The Copilot Language Server enables any editor or IDE to integrate with GitHub
> L4: Copilot via the language server protocol.
> L97: The Language Server Protocol (LSP) is used to communicate with

## 星数曲线

```mermaid
xychart-beta
    title "github/copilot-language-server-release 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-26"]
    y-axis "stars" 295 --> 299
    line [296, 297, 296, 297, 298, 298]
```

2026-11-27 296 → 2026-12-26 298（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d4618bbfca7b` · [字段定义](../../DATASET.md)*
