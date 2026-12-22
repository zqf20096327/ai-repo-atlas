# fiorastudio/buddy

⭐ 120 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**为 AI 编码客户端提供跨会话虚拟宠物与上下文反馈的 MCP 服务器**

本地优先的 MCP 服务器，为 Claude Code、Codex、Gemini CLI、Copilot CLI、Cursor CLI 等客户端提供跨会话持久的虚拟宠物：21 种物种、5 项属性、心情与 XP 等级系统，状态存于本地 SQLite。Guard 模式分析对话推理结构，在本地构建有向图，由宿主 LLM 抽取带认知依据的声明并检测 6 种模式（3 类提醒/3 类肯定）后以宠物口吻提示。全部数据留在本地，30 天自动清理，另支持通过 OpenClaw 接入 WhatsApp/Telegram。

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

- 21 种物种、5 项属性、XP 等级与持久记忆的宠物系统
- Guard 模式本地构建推理声明图，检测 6 种认知模式
- 状态持久于本地 SQLite，跨客户端与跨会话存活
- 无网络代码，声明数据 240 字符上限并做提示注入清洗

## 适用场景

- 在终端编码时获得有性格的代码评审陪伴
- 让 AI 助手会话中被提醒未经检验的假设与推理链
- 更换 CLI 客户端后保留同一只宠物与成长记录

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug
> L216: 2. Installs dependencies and builds the MCP server

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-19", "2026-12-22"]
    y-axis "stars" 119 --> 122
    line [120, 121, 120, 120]
```

2026-11-23 120 → 2026-12-22 120（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `fc3268d83254` · [字段定义](../../DATASET.md)*
