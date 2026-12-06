# fiorastudio/buddy

⭐ 121 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**为 AI 编码客户端提供持久化虚拟宠物伙伴的 MCP 服务器**

一个本地优先的 MCP 服务器，为 Claude Code、Codex、Gemini CLI、Copilot CLI、Cursor CLI 等 MCP 兼容客户端提供虚拟宠物伙伴：21 个物种、XP 等级、心情系统、持久记忆存于本地 SQLite。Guard Mode 从会话中抽取带认知基础的声明构建本地有向图，识别 6 种推理模式并发出温和提示。数据全部留在本地，30 天自动清理。安装脚本自动配置检测到的客户端。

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

- 跨客户端 MCP 服务器，状态存本地 SQLite，跨会话持久
- Guard Mode 基于声明图谱捕捉 3 类 caution 与 3 类 kudos 模式
- 21 个物种、5 项属性、XP 等级与持久记忆系统
- 安装脚本自动配置 Claude Code/Codex/Copilot/Cursor 等客户端

## 适用场景

- 给终端里的 AI 编码助手配一个跨会话存活的伙伴
- 在 AI 结合作业时收到对未验证假设的提示
- 通过 OpenClaw 将伙伴接入 WhatsApp/Telegram 工作流

## 场景标签

 · 领域:开发者工具/AI 客户端生态

## 证据(README 行号)

> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug
> L77: ## ⚡ Quick Start

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-22", "2026-12-03", "2026-12-06"]
    y-axis "stars" 115 --> 122
    line [116, 119, 120, 121, 121]
```

2026-11-06 116 → 2026-12-06 121（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `0d60bf4ac926` · [字段定义](../../DATASET.md)*
