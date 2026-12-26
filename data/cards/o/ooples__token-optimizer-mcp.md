# ooples/token-optimizer-mcp

⭐ 617 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ooples/token-optimizer-mcp) · [官网](https://www.npmjs.com/package/@ooples/token-optimizer-mcp) · 个人维护

**为 AI 编码代理降低 token 成本与配额消耗的本地 MCP 工具**

以 hooks、代理和 MCP 服务器三种形式运行在 Claude Code、Codex、Copilot、Gemini 等 16 个客户端上：拦截过大的读取/搜索调用并替换为缓存与受限版本，压缩工具输出并保持缓存前缀稳定，按项目维护知识图记录代理工作结论以避免重复推导，并按订阅配额节奏优化消耗。全部本地运行，无需账号，MIT 许可，要求 Node.js 22.18+ 或 24.11+。提供 assist/enforce/advise/off 四种模式与本地仪表盘记录节省数据。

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

- Hooks 拦截过大的 Read/Grep 调用，重读文件仅返回 diff
- 代理压缩请求体并保持缓存前缀以降低计费
- 按项目知识图跨会话记录发现与决策
- 自测节省并按客户端/操作归因，公开失败案例数据

## 适用场景

- 在使用 Claude Code 等代理时降低 SWE-bench 类任务的 token 开销
- 订阅配额有限时优化每小时可完成的工作量
- 多客户端环境下统一记录各代理的 token 节省情况

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8:  Hooks, a proxy, and an MCP server for Claude Code, Codex, Copilot, Gemini, Antigravity and 12 more clients.
> L240:  Supported clients

## 星数曲线

```mermaid
xychart-beta
    title "ooples/token-optimizer-mcp 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 592 --> 617
    line [594, 595, 596, 597, 598, 599, 600, 604, 605, 606, 607, 609, 610, 611, 614, 615, 615]
```

2026-11-27 594 → 2026-12-26 615（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4d43b8ed2859` · [字段定义](../../DATASET.md)*
