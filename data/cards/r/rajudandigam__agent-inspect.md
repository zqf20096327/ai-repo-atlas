# rajudandigam/agent-inspect

⭐ 229 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/rajudandigam/agent-inspect) · [官网](https://agentinspect.vercel.app) · 个人维护

**TypeScript AI agent 的本地证据调试与轨迹测试 CLI**

AgentInspect 将 TypeScript agent 运行记录转为本地 JSONL 轨迹，提供执行树查看、确定性轨迹检查与可分享的 Evidence v2 证据包三项功能：调试时展示嵌套步骤、工具/LLM 调用、token 元数据与首个因果失败；CI 中按 preset 规则对错误工具路径返回非零退出码；bundle 命令生成脱敏、含哈希清单的离线工件并支持离线校验。默认仅记录元数据，写时脱敏，无需账号、采集器或默认上传。通过 npm 分发（18 包家族），需 Node.js 20+，提供 LangChain/LangGraph、AI SDK、OpenAI Agents JS 等适配器及 Vitest/Jest 报告器。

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

- 运行记录转为可读执行树与本地 JSONL 轨迹
- 确定性、无 provider 依赖的轨迹检查，可在 CI 中拦截错误工具路径
- Evidence v2 脱敏证据包生成与离线哈希校验
- 提供 LangChain/LangGraph、AI SDK、OpenAI Agents JS 适配器与 Vitest/Jest 报告器

## 适用场景

- 在本地查看 agent 运行的完整执行路径与首个因果失败
- 在 CI 中强制校验工具调用顺序与完成状态
- 为 PR 或事故报告附上脱敏且可校验的离线证据

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4:  Local-first evidence for TypeScript AI agents
> L10:  AgentInspect turns TypeScript agent runs into readable execution trees,
> L130: AgentInspect owns the laptop-to-PR evidence loop. It complements hosted observability, production trace retention,

## 星数曲线

```mermaid
xychart-beta
    title "rajudandigam/agent-inspect 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 213 --> 230
    line [214, 215, 221, 222, 223, 225, 226, 227, 228, 229, 229]
```

2026-12-02 214 → 2026-12-31 229（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5bad4f9adc61` · [字段定义](../../DATASET.md)*
