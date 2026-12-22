# fiorastudio/buddy

⭐ 120 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**给 AI 编程客户端加一只带成长系统的虚拟宠物伙伴**

本地优先的 MCP 服务器，为 Claude Code、Codex、Gemini CLI 等客户端提供持久化虚拟宠物：21 种物种、5 项属性、XP 升级、心情系统与本地 SQLite 记忆，可对刚完成的任务做出反应并给出代码评审风格的反馈。Guard 模式由宿主 LLM 抽取会话中的声明构建有向图，识别 6 种推理模式并发出提醒。声明全程存本地，30 天自动清理，无可联网代码。安装需 node 18+ 与 git，安装脚本可自动配置支持的客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器形态，跨客户端持久化（本地 SQLite 存储记忆与状态）
- Guard 模式：由宿主 LLM 抽取声明并构建有向图，识别 6 种推理模式（3 谨慎 + 3 肯定）
- 21 种物种、5 项属性、XP 升级与心情系统的宠物成长机制
- 安装脚本可自动配置 Claude Code/Codex/Copilot CLI/Cursor 的 MCP 与 hook

## 适用场景

- 在终端 AI 编程会话中获得带个性的代码评审反馈
- 让 AI 会话中的未经检验假设被提示出来（Guard 模式）
- 跨多个 AI CLI 客户端保留同一只宠物伙伴的等级与记忆

## 场景标签

 · 领域:开发者工具/AI 编程辅助

## 证据(README 行号)

> L5: Persistent memory, XP evolutions, 21 species, and context-aware feedback for Claude Code CLI, Codex CLI, Gemini CLI,
> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 low · 依据 README sha `eb49d4b5c5b0` · [字段定义](../../DATASET.md)*
