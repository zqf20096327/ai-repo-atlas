# fiorastudio/buddy

⭐ 121 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**给 AI 编程助手的 MCP 虚拟宠物：陪伴并给出语境化代码反馈**

一个本地优先的 MCP 服务器，为 Claude Code、Codex、Gemini CLI、Copilot CLI、Cursor CLI 等 MCP 客户端提供跨会话持久的虚拟宠物。宠物存于本地 SQLite，含 21 个物种、5 项属性、心情与 XP 升级系统。Guard Mode 从对话构建本地有向图，由宿主 LLM 抽取带认知依据的声明，检测 6 种推理模式并提示。无网络代码，数据 30 天自动清理。安装脚本可自动配置支持的客户端，需 node 18+ 与 git。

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

- 本地 SQLite 持久化的宠物状态，跨客户端、跨会话存活
- Guard Mode 构建本地推理有向图，检测 6 种推理模式
- 21 个物种、5 项属性、XP 升级与心情系统
- 一条命令安装并可自动配置支持的 CLI 客户端

## 适用场景

- 在终端编码时获得有性格的陪伴与代码反馈
- 让工具在 AI 助手附和时提示值得质疑的假设
- 通过 OpenClaw 把宠物接入 WhatsApp/Telegram 工作流

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug
> L96: > Requires `node` 18+ and `git`. Use `--no-onboard` to skip the wizard in CI.

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-22", "2026-12-03", "2026-12-05"]
    y-axis "stars" 115 --> 122
    line [117, 116, 119, 120, 121, 121]
```

2026-11-02 117 → 2026-12-05 121（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `82a4b3b51c44` · [字段定义](../../DATASET.md)*
