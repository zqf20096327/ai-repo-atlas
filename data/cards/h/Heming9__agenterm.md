# Heming9/agenterm

⭐ 107 · Go · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/Heming9/agenterm) · 个人维护 · 中文 README

**让 AI agent 经 MCP 控制任意远程电脑的终端协助工具**

提供 Rust 编写的轻量 CLI 客户端（约 1 MB），配合 MCP 服务端实现 AI agent 对远程电脑的终端级协助：agent 创建邀请链接，目标电脑用户在 CLI 中授权后建立 WebSocket 连接，agent 即可下发终端命令并读取输出；支持交互式任务、断线自动重连、可选 P2P 文件传输，无需 SSH。连接仅具备目标用户权限，非远程桌面。可使用托管服务或自部署服务器，支持 macOS/Linux/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP Streamable HTTP 接入 agent，一条邀请命令完成授权连接
- Rust CLI 客户端仅约 1 MB，无需 SSH，支持三平台
- 支持交互式终端任务与临时断网后的自动重连
- 提供托管服务（agenterm.net）与 RepoCloud 一键自部署

## 适用场景

- 让 agent 协助同事或客户排查远程电脑的环境与日志
- 远程帮家人处理电脑问题，对方只需运行客户端授权
- 在另一台开发机或服务器上沿用现有 agent 操作终端
- 连接多台测试机检查环境并汇总结果

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  Let an AI agent assist with a remote computer through one authorized connection command.
> L26: 1. **Connect your agent:** Add the MCP service `https://agenterm.net/mcp` to an agent that supports Streamable HTTP
> L47:  Agenterm architecture: AI Agent connects over MCP to the Server, which relays commands and results over WebSocket 

## 星数曲线

```mermaid
xychart-beta
    title "Heming9/agenterm 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-13", "2026-11-21", "2026-11-26", "2026-11-30"]
    y-axis "stars" 23 --> 114
    line [30, 102, 105, 106, 107, 107]
```

2026-11-02 30 → 2026-11-30 107（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `6419b0afe841` · [字段定义](../../DATASET.md)*
