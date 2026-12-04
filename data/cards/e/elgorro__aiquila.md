# elgorro/aiquila

⭐ 41 · PHP · MIT · 推送 2026-12-01 · [GitHub](https://github.com/elgorro/aiquila) · 个人维护

**自托管 Nextcloud 的私有 AI：MCP 服务器+内置应用+一键部署**

将 AI 接入自托管 Nextcloud 的三层组件体系，可独立或组合使用：MCP 服务器向任意 MCP 兼容客户端开放 402 个工具（覆盖文件、日历、任务、联系人、Talk、Deck、Mail、照片等 47 类）；原生 Nextcloud 应用在界面内提供聊天、文本改写与 Coworkers 可复用任务；另有 Hetzner 一键部署脚本（含 Traefik、CrowdSec、TLS）。数据留在自有服务器，由管理员决定可用的 AI 提供商并按用户/组限制。MCP 服务器本身不含模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器提供 402 个工具、47 类 Nextcloud 操作
- 支持本地模型后端（Ollama/LM Studio/llama.cpp），数据不出自有基础设施
- Coworkers 保存可复用 AI 任务，对话可限定到指定文件夹
- aiquila-hetzner 单命令部署含反代、入侵防护与 TLS

## 适用场景

- 让 AI 助手直接读写我的 Nextcloud 文件、日历与任务
- 在 Nextcloud 界面内对文档提问和改写文本
- 用本地模型搭建不外发数据的私有 AI

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L16: **MCP Server** — A Model Context Protocol server that gives any MCP-compatible AI assistant secure access to your N
> L10: AIquila brings AI to your self-hosted Nextcloud. Instead of keeping your files, notes, tasks and recipes locked ins

## 星数曲线

```mermaid
xychart-beta
    title "elgorro/aiquila 星数(近 4 点)"
    x-axis ["2026-11-01", "2026-11-13", "2026-11-15", "2026-12-04"]
    y-axis "stars" 38 --> 42
    line [39, 40, 41, 41]
```

2026-11-01 39 → 2026-12-04 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `131ed799c25e` · [字段定义](../../DATASET.md)*
