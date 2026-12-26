# PyModel/antigravity-mcp

⭐ 171 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/PyModel/antigravity-mcp) · [官网](https://github.com/PyModel/antigravity-mcp#install) · 个人维护

**把 Pi/OpenCode/Codex/Claude Code 等编码代理接入 Antigravity 模型的 MCP 桥**

一个 MCP stdio 服务器，让支持本地 MCP 的编码代理客户端通过已认证的 Antigravity CLI（agy）调用 Gemini 4 Neon 等模型执行研究、代码评审与实现任务。机制包括：模型 ID 解析到账号实时库存、会话保持与 follow_up 续聊、用量与部分失败上报、AGY_MAX_OUTPUT_CHARS 截断输出、AGY_DEFAULT_MODEL 自动选择或 set_model 固定。要求 macOS/Linux、Node.js 20+ 与已认证的 agy（建议 1.5.22+），Windows 为实验性。独立维护的集成，非 Google 官方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 agy CLI 将四个编码代理客户端桥接到 Antigravity 模型
- 模型 ID 实时解析、可保存的 set_model 固定与 Gemini 4 优先的自动路由链
- 可恢复会话（follow_up）与用量/部分失败诊断上报
- Claude Code 原生插件一键安装并带 /agy 实时监控面板

## 适用场景

- 在 Claude Code/Codex 等代理中把部分任务委派给 Gemini 模型
- 按订阅计划与实时库存选择可用的 Antigravity 模型档位
- 在多个客户端间保持可续接的委派会话

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Connect your coding agent to Antigravity models for research, code review, and implementation.** Use Pi, OpenCode
> L109:  Pi, OpenCode, Codex, or Claude Code connects through Antigravity MCP to an available AGY model such as Gemini 4 N
> L141: - macOS or Linux, with a coding-agent host that supports local MCP stdio (serves **MCP `2026-07-28`** with `server

## 星数曲线

```mermaid
xychart-beta
    title "PyModel/antigravity-mcp 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 0 --> 186
    line [15, 16, 17, 33, 38, 39, 42, 44, 43, 46, 147, 151, 150, 154, 155, 156, 157, 169, 168, 169, 170, 171]
```

2026-11-27 15 → 2026-12-26 171（+156）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `64e42778749f` · [字段定义](../../DATASET.md)*
