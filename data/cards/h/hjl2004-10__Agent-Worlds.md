# hjl2004-10/Agent-Worlds

⭐ 10 · Python · MIT · 推送 2026-09-07 · [GitHub](https://github.com/hjl2004-10/Agent-Worlds) · 个人维护 · 中文 README

**让 LLM 驱动的 NPC 在像素世界中自主生活与协作的多智能体 OS**

以 FastAPI 后端加 React 前端构建的 2D 像素世界：放置的 NPC 自主游走、相遇后自发对话，具备 RAM 缓冲加 HJL 文件的分层记忆。通过一行配置的技能系统赋予 NPC 能力（编程、导航、浏览、漫画流水线等 10 种），支持 MCP 协议接入外部工具服务器、多世界切换、玩家直接与 NPC 交流，以及多 NPC 协作的漫画生产流水线。工具调用要求 Anthropic 兼容 API，OpenAI 格式仅支持对话。安装需 Python 3.10+ 与 Node.js 18+，并自备 LLM API key。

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

- 碰撞驱动的社交引擎：NPC 在地图相遇后自主决定对话
- 技能系统：一行配置合并工具定义与提示词，含 10 种内置技能
- 支持 MCP 协议连接外部工具服务器并自动发现工具
- 分层记忆：会话内 RAM 缓冲 + HJL 文件持久化历史

## 适用场景

- 搭建 AI NPC 自主生活与社交的模拟世界
- 用多 NPC 流水线协作产出漫画内容
- 以玩家身份与 NPC 实时对话交流
- 通过 MCP 扩展 NPC 的外部工具能力

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: Agent-Worlds is an **operating system for AI agents**. You drop NPC characters into a 2D pixel-art world, and they:
> L31: - **MCP protocol** — Connect external tool servers (browser, database, etc.)
> L47: > **Important:** Tool use (function calling) currently requires the **Anthropic-compatible API** (`provider: "claud

## 星数曲线

```mermaid
xychart-beta
    title "hjl2004-10/Agent-Worlds 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-20 10 → 2026-12-21 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c3fc82b880ab` · [字段定义](../../DATASET.md)*
