# rajudandigam/agent-inspect

⭐ 225 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/rajudandigam/agent-inspect) · [官网](https://agentinspect.vercel.app) · 个人维护

**TypeScript AI Agent 的本地证据调试与轨迹测试工具**

面向 TypeScript AI Agent 的本地调试与 CI 防护工具：将 Agent 运行记录保存为本地 JSONL，生成可读的执行树（含工具调用、LLM 调用、模型/token 元数据、时长与错误），支持确定性轨迹检查在 CI 中拦截错误工具路径，并可生成脱敏、可离线哈希校验的 Evidence v2 共享包。无需账号、采集器或默认上传，捕获默认仅记录元数据；通过官方适配器接入 LangChain/LangGraph、AI SDK、OpenAI Agents JS 等框架，npm 安装，需 Node.js 20+。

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

- 本地 JSONL 轨迹→可读执行树，展示工具/LLM 调用与首个因果失败
- 确定性、无 provider 依赖的轨迹检查，CI 中规则失败退出码为 1
- 生成脱敏 Evidence v2 包并支持离线哈希验证（verify-safe）
- 官方适配器覆盖 LangChain/LangGraph、AI SDK、OpenAI Agents JS 及 Vitest/Jest

## 适用场景

- 在本地查看一次 Agent 运行的完整执行路径与失败点
- 在 CI 中强制校验工具调用顺序与完成预期
- 为 PR、事故报告附上脱敏且可验证的离线证据包

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4:  Local-first evidence for TypeScript AI agents
> L54: ### Prevent — fail CI on the wrong trajectory
> L130: AgentInspect owns the laptop-to-PR evidence loop. It complements hosted observability, production trace retention,

## 星数曲线

```mermaid
xychart-beta
    title "rajudandigam/agent-inspect 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 211 --> 226
    line [212, 213, 214, 215, 221, 222, 223, 225, 225]
```

2026-11-19 212 → 2026-12-18 225（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `76d1de915d6f` · [字段定义](../../DATASET.md)*
