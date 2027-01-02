# rajudandigam/agent-inspect

⭐ 229 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/rajudandigam/agent-inspect) · [官网](https://agentinspect.vercel.app) · 个人维护

**TypeScript AI Agent 的本地证据调试与轨迹测试工具包**

面向 TypeScript AI Agent 开发者的 CLI 工具包：将 Agent 运行记录为本地 JSONL 轨迹，生成可读的执行树（嵌套步骤、工具/LLM 调用、时长、首个因果失败），并提供确定性、不依赖模型提供方的轨迹检查，可在 CI 中对错误工具路径使构建失败；还可生成脱敏、可离线校验哈希的 Evidence v2 共享包。无账号、无收集器、默认不上传，捕获默认仅元数据。通过官方适配器接入 LangChain/LangGraph、AI SDK、OpenAI Agents JS 等框架，含 Vitest/Jest 报告器与可选 MCP server。MIT 许可，需 Node.js ≥20。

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

- 将 Agent 运行转为可读执行树与本地 JSONL 轨迹，展示工具/LLM 调用与首个因果失败
- 确定性轨迹检查（provider-free），在 CI 中拦截错误的工具/顺序/完成路径
- 生成脱敏、可离线校验文件哈希的 Evidence v2 共享包
- 提供 LangChain、AI SDK、OpenAI Agents JS 官方适配器与 Vitest/Jest 报告器

## 适用场景

- 在 CI 中防止 Agent 走错工具调用路径
- 本地调试嵌套 Agent 步骤并定位首个因果失败
- 为 PR 或事件报告附上脱敏、可验证的离线证据包
- 用 TraCeContract/suites 做程序化轨迹断言

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L4:  Local-first evidence for TypeScript AI agents
> L10:  AgentInspect turns TypeScript agent runs into readable execution trees,

## 星数曲线

```mermaid
xychart-beta
    title "rajudandigam/agent-inspect 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 213 --> 230
    line [214, 215, 221, 222, 223, 225, 226, 227, 228, 229, 229]
```

2026-12-04 214 → 2027-01-02 229（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `eb0ae6cf1144` · [字段定义](../../DATASET.md)*
