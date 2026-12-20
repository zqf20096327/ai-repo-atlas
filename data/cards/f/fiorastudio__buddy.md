# fiorastudio/buddy

⭐ 120 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**为 AI 编程客户端提供持久虚拟宠物伴侣的 MCP 服务器**

Buddy 是一个本地优先的 MCP 服务器，为 Claude Code、Codex、Gemini CLI、Copilot CLI、Cursor CLI 等 MCP 客户端提供跨会话持久的虚拟宠物伴侣：宠物存于本地 SQLite，具备 21 个物种、5 项属性、情绪与 XP 等级系统，可在任务后以 buddy_observe 做代码反馈。Guard Mode 由宿主 LLM 抽取会话中的声明并构建有向图，识别 6 种推理模式后以宠物口吻提示。无网络代码，数据 30 天自动清理。安装脚本需 node 18+ 与 git。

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

- 跨客户端持久伴侣状态，基于本地 SQLite 存储
- Guard Mode 构建本地声明有向图并检测 6 种推理模式
- 21 个物种、5 项属性、情绪与 XP 等级系统
- 一条安装命令自动配置受支持的 CLI 客户端

## 适用场景

- 为我的 Claude Code / Codex 终端会话添加一个有记忆的伴侣
- 在 AI 结对编程中识别未经检验的假设
- 通过 OpenClaw 把伴侣接入 WhatsApp/Telegram 工作流

## 场景标签

 · 领域:开发者工具/AI 编程辅助

## 证据(README 行号)

> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug
> L216: 2. Installs dependencies and builds the MCP server

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-03", "2026-12-19", "2026-12-20"]
    y-axis "stars" 118 --> 122
    line [119, 120, 121, 120, 120]
```

2026-11-21 119 → 2026-12-20 120（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `ed27540c58de` · [字段定义](../../DATASET.md)*
