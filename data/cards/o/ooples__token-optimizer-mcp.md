# ooples/token-optimizer-mcp

⭐ 615 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ooples/token-optimizer-mcp) · [官网](https://www.npmjs.com/package/@ooples/token-optimizer-mcp) · 个人维护

**降低 AI 编码代理 token 开销的 MCP 工具集**

以 hooks、代理与 MCP 服务器三种形式运行，拦截或改写代理的冗余工具调用：重复读取文件只返回 diff、超界读取路由到有界替换、按缓存前缀计费规则压缩工具输出，并用每项目知识图谱跨会话记录发现与决策。支持 16 个客户端（Claude Code、Codex、Copilot CLI、Gemini CLI、Cursor 等），全部本地运行，MIT 许可。README 附 SWE-bench 成本对比与同业对比数据，并声明小样本方差大。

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

- hooks/proxy/MCP 服务器三种机制，assist/enforce/advise/off 四种模式
- 每项目知识图谱跨会话记忆发现与决策，携带一条约 150 tokens
- 面向 prompt 缓存计费优化（缓存前缀 0.1×、重写 1.25×）
- 本地仪表盘记录每客户端、每操作的节省归因

## 适用场景

- 降低 Claude Code 等编码代理的 API/订阅 token 开销
- 让代理在会话间保留项目结论，避免重复推导
- 审计代理工具调用中可压缩或可拒绝的大体积读取

## 场景标签

`编码 Agent` `知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8:  Hooks, a proxy, and an MCP server for Claude Code, Codex, Copilot, Gemini, Antigravity and 12 more clients.
> L181: - **Stops the expensive call before it happens.** On clients with a
> L203: 2. **The proxy** sits between the client and the provider, compressing request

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d0108c80de0f` · [字段定义](../../DATASET.md)*
