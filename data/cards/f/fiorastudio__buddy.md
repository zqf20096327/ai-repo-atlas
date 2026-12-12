# fiorastudio/buddy

⭐ 121 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**AI 编程助手的虚拟宠物伴侣：跨客户端持久记忆与守护式反馈**

一个本地优先的 MCP 服务器，为 Claude Code、Codex、Gemini CLI 等编程助手提供虚拟宠物伴侣：宠物状态存于本地 SQLite，跨会话与跨客户端持久存在，含 21 个物种、5 项属性、心情与 XP 升级系统。Guard Mode 会从对话中抽取带认知依据标注的声明，构建本地有向图并按 6 种模式给出温和提醒；数据不出本机，30 天自动清理。安装脚本克隆仓库到 ~/.buddy/server 并自动配置支持的客户端。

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

- 21 个物种、5 项属性、XP 升级与持久记忆的伴侣系统
- Guard Mode：本地知识图抽取声明并按 6 种推理模式提醒
- 以 MCP 服务器形式跨 Claude Code/Codex/Gemini/Copilot/Cursor CLI 运行
- 全部数据本地存储（SQLite），无网络代码，30 天自动清理

## 适用场景

- 给 AI 编程会话添加一个跨客户端的持久虚拟宠物
- 在 AI 与人相互附和时获得推理假设的提醒
- 在 WhatsApp/Telegram 工作流中通过 OpenClaw 使用伴侣

## 场景标签

 · 领域:开发者工具/AI 编程助手生态

## 证据(README 行号)

> L5: Persistent memory, XP evolutions, 21 species, and context-aware feedback for Claude Code CLI, Codex CLI, Gemini CLI,
> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-22", "2026-12-03", "2026-12-12"]
    y-axis "stars" 118 --> 122
    line [119, 120, 121, 121]
```

2026-11-13 119 → 2026-12-12 121（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `60008d59b28a` · [字段定义](../../DATASET.md)*
