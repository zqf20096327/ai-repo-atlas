# fiorastudio/buddy

⭐ 121 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**为 AI 编程客户端提供跨会话持久陪伴宠物的 MCP 服务器**

以 MCP 服务器形式运行的本地虚拟宠物伴侣：存储在本地 SQLite 中跨会话与客户端持久存在，提供 21 个物种、5 项属性、心情系统、XP 升级与持久记忆。Guard Mode 从对话构建本地有向图，按 8 类认知依据标注声明并输出 6 种提醒模式。安装脚本自动配置支持的 CLI 客户端，数据全部本地保存、30 天自动清理，无网络代码。需要 Node.js 18+ 与 git。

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

- 本地 SQLite 持久化，跨客户端与终端重启保留伴侣状态
- Guard Mode 基于本地声明图谱检测推理模式，每次 observe 约 500-1000 额外 token
- 21 个物种、5 项属性、XP 等级与持久记忆的养成系统
- 一条命令安装并自动配置支持的 CLI 客户端

## 适用场景

- 在 Claude Code、Codex、Cursor 等 CLI 中保留跨会话的编程伴侣
- 在 AI 与人共同基于未验证假设推进时收到提醒
- 通过 OpenClaw 把伴侣接入 WhatsApp/Telegram 工作流

## 场景标签

 · 领域:开发者工具/AI 客户端配套

## 证据(README 行号)

> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug
> L5: Persistent memory, XP evolutions, 21 species, and context-aware feedback for Claude Code CLI, Codex CLI, Gemini CLI,

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-22", "2026-12-03", "2026-12-07"]
    y-axis "stars" 115 --> 122
    line [116, 119, 120, 121, 121]
```

2026-11-07 116 → 2026-12-07 121（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `80314e1e775d` · [字段定义](../../DATASET.md)*
