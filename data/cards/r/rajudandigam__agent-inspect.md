# rajudandigam/agent-inspect

⭐ 229 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/rajudandigam/agent-inspect) · [官网](https://agentinspect.vercel.app) · 个人维护

**TypeScript AI agent 的本地证据调试与轨迹测试工具包**

面向 TypeScript AI agent 开发者的本地优先调试工具：将 agent 运行记录为本地 JSONL，生成可读的执行树、确定性的轨迹检查与可离线校验的 Evidence v2 证据包，无需账号、采集器或默认上传。提供 view/report/explain 查看执行路径，check 在 CI 中对工具调用顺序等预期做确定性断言，bundle/verify-safe 生成脱敏且哈希可校验的共享产物。默认仅元数据捕获，写盘前按键名脱敏。通过 npm 分发，提供 LangChain/LangGraph、AI SDK、OpenAI Agents JS 等适配包与 Vitest/Jest 报告器。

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

- 将 agent 运行转为可读执行树，含工具/LLM 调用、token 元数据与首个因果失败
- 确定性、无 provider 依赖的轨迹检查，可在 CI 中失败退出
- Evidence v2 脱敏证据包支持离线哈希校验
- 18 个包组成的固定发布组，含框架适配与 Vitest/Jest 集成

## 适用场景

- 在 CI 中拦截走错工具路径的 agent 运行
- 本地排查 agent 多步执行中的因果失败
- 生成脱敏证据包附到 PR 或事故报告

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10:  AgentInspect turns TypeScript agent runs into readable execution trees,
> L58: Checks are deterministic and provider-free: the same trace and rules produce the same result. Start with a preset, 
> L108: |LangChain / LangGraph|`agent-inspect` + `@agent-inspect/langchain`|LangGraph guide|

## 星数曲线

```mermaid
xychart-beta
    title "rajudandigam/agent-inspect 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 213 --> 230
    line [214, 215, 221, 222, 223, 225, 226, 227, 228, 229, 229]
```

2026-12-03 214 → 2027-01-01 229（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8fcdc40c0b96` · [字段定义](../../DATASET.md)*
