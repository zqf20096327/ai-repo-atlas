# fiorastudio/buddy

⭐ 122 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**给 AI 编程 CLI 配的持久虚拟宠物伴侣，带代码评审式提醒**

以 MCP 服务器形式运行的开源虚拟宠物伴侣，面向使用 Claude Code、Codex、Gemini、Copilot、Cursor CLI 等 MCP 客户端的开发者。宠物状态存于本地 SQLite，跨会话与跨客户端持久；21 个物种、5 项属性、心情与 XP 等级系统构成养成机制。Guard Mode 由宿主 LLM 提取对话中的声明并构建本地有向图，检测 6 种推理模式后以宠物语气给出提醒；无网络代码，数据留在本地，30 天自动清理。安装需 node 18+ 与 git。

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

- 以 MCP 服务器接入多种 CLI 客户端，一键安装脚本自动配置
- 持久化宠物系统：21 物种、5 属性、心情与 XP 等级
- Guard Mode 检测 6 种推理模式（3 谨慎 + 3 肯定）并给出提醒
- 本地 SQLite 存储，无网络代码，支持 buddy_forget 清除数据

## 适用场景

- 在终端编程时让 AI 客户端带有个性化的代码反馈
- 发现与 AI 对话中被双方忽略的未验证假设
- 跨多个 MCP 客户端保留同一宠物伴侣状态

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Persistent memory, XP evolutions, 21 species, and context-aware feedback for Claude Code CLI, Codex CLI, Gemini CLI,
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug
> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-28", "2027-01-02"]
    y-axis "stars" 119 --> 122
    line [121, 120, 121, 121]
```

2026-12-04 121 → 2027-01-02 121（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `c6b1750ecb5b` · [字段定义](../../DATASET.md)*
