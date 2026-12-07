# ooples/token-optimizer-mcp

⭐ 600 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ooples/token-optimizer-mcp) · [官网](https://www.npmjs.com/package/@ooples/token-optimizer-mcp) · 个人维护

**为 AI 编码代理降低 token 成本的 hooks/proxy/MCP 服务器**

通过 hooks、proxy 与 MCP 服务器三套机制减少 AI 编码代理的 token 消耗：拦截超大读文件调用并替换为缓存的有界调用、重读文件只返回 diff、按缓存前缀稳定方式压缩工具输出、以 per-project 知识图谱跨会话沉淀发现，并检测订阅计划按配额节流。提供 assist/enforce/advise/off 四种模式与本地 dashboard 记录逐项节省。README 附带 SWE-bench Verified 对照实验与竞品对比数据，并注明样本小、方差大。运行需 Node.js 22.18+，全部本地运行，MIT 许可。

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

- hooks 在调用前拦截超大 Read/Grep/cat 并路由到缓存有界替代
- per-project 知识图谱跨会话回灌发现与决策
- proxy 压缩请求体并保持缓存前缀稳定（缓存读 0.1×计费）
- 支持 16 个客户端，本地运行，遥测默认关闭

## 适用场景

- 在使用 Claude Code/Codex 等编码代理时降低每次任务的 token 开销
- 按订阅配额优化完成的工作量而非按美元计费的开销
- 让代理跨会话记住之前会话的结论与死胡同

## 场景标签

`编码 Agent` `知识图谱` · 领域:编码与开发

## 证据(README 行号)

> L8:  Hooks, a proxy, and an MCP server for Claude Code, Codex, Copilot, Gemini, Antigravity and 12 more clients.
> L193: 1. **Hooks** sit in front of the client's built-in tools. In `enforce` mode a large

## 星数曲线

```mermaid
xychart-beta
    title "ooples/token-optimizer-mcp 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 556 --> 604
    line [560, 576, 577, 578, 579, 582, 586, 587, 588, 590, 591, 594, 595, 596, 597, 598, 599, 600, 600]
```

2026-11-07 560 → 2026-12-07 600（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3aee5fca2ac4` · [字段定义](../../DATASET.md)*
