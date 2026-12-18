# fiorastudio/buddy

⭐ 121 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**为 AI 编程 CLI 提供可携带的虚拟宠物伙伴与代码审查反馈**

以 MCP 服务器形式运行的本地虚拟宠物：持久化于本地 SQLite，跨 Claude Code、Codex、Gemini、Copilot、Cursor 等客户端存续，提供 21 个物种、5 项属性、心情与 XP 升级系统。Guard Mode 由宿主 LLM 抽取会话中的声明并构建本地有向图，检测 6 种推理模式后以宠物口吻给出提醒；全部数据留在本地，30 天自动清理。安装脚本可自动配置支持的客户端，需 Node 18+ 与 git。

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

- 跨客户端 MCP 服务器，状态持久化于本地 SQLite
- Guard Mode 基于声明图检测 6 种推理模式并给出提醒
- 21 个物种、5 项属性、心情与 XP 升级的宠物系统
- 安装脚本自动配置已检测到的 CLI 客户端

## 适用场景

- 在终端编程会话中获得有性格的代码审查反馈
- 让 AI 编程助手在推理存疑时收到提醒
- 跨多个 AI CLI 客户端保持同一个伙伴状态

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug
> L104: |Client|Status|

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-12-03", "2026-12-18"]
    y-axis "stars" 118 --> 122
    line [119, 120, 121, 121]
```

2026-11-19 119 → 2026-12-18 121（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `baf21432f7cf` · [字段定义](../../DATASET.md)*
