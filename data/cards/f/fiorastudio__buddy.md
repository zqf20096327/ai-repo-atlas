# fiorastudio/buddy

⭐ 121 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**给 AI 编程客户端加虚拟宠物伙伴：持久记忆、成长与代码审查反馈**

Buddy 是一个本地优先的 MCP 服务器，为 Claude Code、Codex、Gemini CLI、Copilot CLI、Cursor CLI 等 MCP 兼容客户端提供跨会话、跨客户端持久的虚拟宠物伙伴：数据存于本地 SQLite，随编码获得 XP 升级，含 21 个物种、5 项属性与心情系统。其 Guard 模式由宿主 LLM 抽取会话中的声明与类型化边，构建本地有向图并按 6 种模式给出提醒，运行有 30ms 检测预算、200 条声明上限等参数约束。需 Node 18+ 与 git，安装脚本克隆到 ~/.buddy/server 并构建。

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

- 本地 SQLite 持久化，跨客户端与跨会话保持伙伴状态
- Guard 模式基于本地声明图谱（8 种认知依据、4 种边类型）产出提醒
- 21 个物种、5 项属性、XP 等级与心情系统
- 安装脚本自动检测并配置多个 CLI 客户端的 MCP 与 hook

## 适用场景

- 在多个 AI 编程 CLI 间保留同一伙伴的记忆与等级
- 在编码会话中获得带个性的代码审查式反馈
- 用 Guard 模式提示会话中未经验证的关键假设

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Persistent memory, XP evolutions, 21 species, and context-aware feedback for Claude Code CLI, Codex CLI, Gemini CLI,
> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-19", "2026-12-28", "2026-12-29"]
    y-axis "stars" 119 --> 122
    line [120, 121, 120, 121, 121]
```

2026-11-30 120 → 2026-12-29 121（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `edba3f805a3b` · [字段定义](../../DATASET.md)*
