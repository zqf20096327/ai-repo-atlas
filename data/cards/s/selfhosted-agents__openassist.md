# selfhosted-agents/openassist

⭐ 4 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/selfhosted-agents/openassist) · [官网](https://selfhosted-agents.github.io/openassist/) · 个人维护

**面向个人用户的自托管安全隔离型 AI 助手**

为单人部署的自托管助手，提供聊天、读取授权文件夹、网页搜索、Markdown 记忆与社区插件（MCP 服务器）运行等功能。核心机制是默认模型可能被诱导：API 密钥存于独立金库、所有外联经白名单代理、不可逆操作先展示确认卡片、不可信代码在无网络无密钥的容器中运行。部署为 14 个 Docker 容器，仅支持 Linux/macOS，处于 pre-release 阶段，大多数代码由 AI 编写并由维护者审核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型进程不持有密钥，出口经密钥金库按需注入
- 所有外联经主机白名单代理，无自由出网路由
- 不可逆操作先显示确切命令/URL/消息的确认卡片
- 插件各自容器隔离，shell 命令在无网络无密钥容器中运行

## 适用场景

- 在本地或自托管服务器上运行个人助手，读取授权文件夹和搜索网页
- 通过 Discord/Telegram 或手机（Tailscale/SSH 隧道）远程使用助手
- 运行社区 MCP 插件并对工具调用逐项审批

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: A self-hosted assistant for one person that chats, reads your folders, searches the web, remembers, and runs communi
> L59: - Chat in a web UI with the model you choose: OpenAI, Anthropic, Ollama, or an OpenAI-compatible endpoint you add.

## 星数曲线

```mermaid
xychart-beta
    title "selfhosted-agents/openassist 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6847f5c96a46` · [字段定义](../../DATASET.md)*
