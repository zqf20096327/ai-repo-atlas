# PyModel/antigravity-mcp

⭐ 155 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/PyModel/antigravity-mcp) · [官网](https://github.com/PyModel/antigravity-mcp#install) · 组织维护

**把 Pi/OpenCode/Codex/Claude Code 等编码代理接入 Antigravity 模型的 MCP 桥**

一个本地 MCP stdio 服务器，将支持 stdio 的编码代理宿主（Pi、OpenCode、Codex CLI、Claude Code）连接到经过认证的 Antigravity CLI（agy），把研究、代码审查、实现等任务委派给账户内的 Gemini 4 等模型运行。提供模型 ID 解析、会话保持、用量上报、部分失败诊断与输出长度上限；支持 set_model 切换模型与 follow_up 续接会话。要求 macOS/Linux、Node.js（推荐 24）与已认证的 agy CLI，从 npm 或源码构建安装。为独立维护的第三方集成。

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

- 通过 MCP stdio 将四个编码代理宿主接入 Antigravity 账户模型
- 模型 ID 解析、会话保持与 follow_up 续接、用量与部分失败上报
- 输出长度可通过 AGY_MAX_OUTPUT_CHARS 封顶
- 附带两个可复用 skills 及独立安装器

## 适用场景

- 在 Claude Code 或 Codex 中把研究/审查任务委派给 Gemini 4 模型
- 保留宿主原有模型与工作流，按任务切换 Antigravity 模型档位
- 跨会话续接被委派的对话以追问或修正结果

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Connect your coding agent to Antigravity models for research, code review, and implementation.** Use Pi, OpenCode
> L23: Choose Gemini 4 Neon or another model in your account's live inventory. The bridge resolves model IDs, preserves co
> L125: Other clients need local MCP stdio support. Hosts without it can use the bundled CLI relay, which has a separate r

## 星数曲线

```mermaid
xychart-beta
    title "PyModel/antigravity-mcp 星数(近 15 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1 --> 169
    line [15, 16, 17, 33, 38, 39, 42, 44, 43, 46, 147, 151, 150, 154, 155]
```

2026-11-23 15 → 2026-12-17 155（+140）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `10ead0b4406d` · [字段定义](../../DATASET.md)*
