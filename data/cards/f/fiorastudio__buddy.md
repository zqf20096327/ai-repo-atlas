# fiorastudio/buddy

⭐ 120 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**AI 编程助手的本地虚拟宠物伴侣：跨客户端持久记忆与代码反馈**

以 MCP 服务器形式运行的本地优先虚拟宠物伴侣，源于 Anthropic 移除 Claude Code 内置 /buddy 后的社区恢复项目。宠物状态存于本地 SQLite，跨会话与跨客户端持久，提供 21 个物种、5 项属性、心情系统、XP 升级与持久记忆。Guard Mode 从对话构建本地有向图，按 8 种认知依据类型提取 claim 并检测 6 种推理模式，以宠物口吻给出提醒。需 Node.js 18+ 与 git，安装脚本自动配置支持的 CLI 客户端。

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

- MCP 服务器实现，跨 Claude Code/Codex/Gemini/Copilot/Cursor 等客户端持久
- Guard Mode 检测 6 种推理模式（caution/kudos），本地有向图与认知依据标注
- 21 物种、5 属性、心情与 XP 升级的陪伴系统
- 数据全本地存储（SQLite），无网络代码，30 天自动清理

## 适用场景

- 在终端 AI 编程会话中获得带个性的代码评审反馈
- 找回并迁移原 Claude Code /buddy 的宠物状态
- 让 AI 编程助手在未验证假设上陷入循环时收到提醒
- 通过 OpenClaw 将宠物接入 WhatsApp/Telegram

## 场景标签

 · 领域:开发者工具/AI 编程辅助

## 证据(README 行号)

> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug
> L216: 2. Installs dependencies and builds the MCP server

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-19", "2026-12-24"]
    y-axis "stars" 119 --> 122
    line [120, 121, 120, 120]
```

2026-11-25 120 → 2026-12-24 120（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1981fb323171` · [字段定义](../../DATASET.md)*
