# fiorastudio/buddy

⭐ 120 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**为 AI 编码客户端提供持久虚拟宠物伴侣的 MCP 服务器**

本地运行的 MCP 服务器，为 Claude Code、Codex、Gemini、Copilot、Cursor 等 CLI 客户端提供跨会话持久的虚拟宠物伴侣：21 种物种、5 项属性、XP 升级、情绪系统与本地 SQLite 记忆。安装脚本可自动配置检测到的客户端，并从 ~/.claude.json 恢复原有的 /buddy 状态。另含 Guard Mode：由宿主 LLM 抽取对话声明并构建本地有向图，按认知基础类型与边类型检测 6 种推理模式并输出提示；数据 30 天自动清理，无网络代码。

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

- 跨客户端持久化伴侣：SQLite 存储会话状态、XP 与记忆
- Guard Mode 从对话构建本地声明图，检测 6 种推理模式
- 21 种物种、5 项属性、情绪系统与等级曲线
- 隐私声明为全本地运行，无网络代码，30 天自动清理

## 适用场景

- 在终端编码时获得带个性的代码反馈与陪护
- 在 AI 结对编程会话中提示未被验证的假设
- 将 Claude Code 中的 /buddy 状态迁移到其他 MCP 客户端

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L62: - **Persistent by default.** Your companion lives in local SQLite, so it survives terminal restarts and client upda
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-19", "2026-12-26"]
    y-axis "stars" 119 --> 122
    line [120, 121, 120, 120]
```

2026-11-27 120 → 2026-12-26 120（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `20bb767bdb8a` · [字段定义](../../DATASET.md)*
