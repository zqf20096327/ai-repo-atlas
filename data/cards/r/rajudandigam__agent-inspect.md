# rajudandigam/agent-inspect

⭐ 223 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/rajudandigam/agent-inspect) · [官网](https://agentinspect.vercel.app) · 个人维护

**TypeScript AI agent 的本地轨迹调试与 CI 检查工具包**

面向 TypeScript agent 开发的本地证据工具：将 agent 运行记录为本地 JSONL 轨迹，生成可读执行树（嵌套步骤、工具调用、LLM 调用、token 元数据、首个因果失败），并提供确定性、不依赖模型提供商的轨迹检查，可在 CI 中对错误工具路径返回非零退出码；还可生成可哈希校验、脱敏的离线 Evidence v2 证据包。通过 npm 安装，需 Node.js 20+，提供 CLI、适配器（LangChain/AI SDK/OpenAI Agents JS）与 Vitest/Jest 报告器，核心功能无需账号、采集器或默认上传。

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

- 本地 JSONL 轨迹捕获，无账号、无采集器、默认不上传
- 确定性、provider-free 的轨迹检查，可在 CI 中拦截错误工具路径
- 生成可脱敏、离线哈希校验的 Evidence v2 证据包
- 提供 LangChain/LangGraph、AI SDK、OpenAI Agents JS 等适配器

## 适用场景

- 在本地查看 agent 一次运行的完整执行树和首个因果失败
- 在 CI 中强制校验工具调用顺序与完成预期
- 向 PR 或事故报告附上脱敏、可校验的离线运行证据

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10:  AgentInspect turns TypeScript agent runs into readable execution trees,
> L53: ### Prevent — fail CI on the wrong trajectory
> L57: Checks are deterministic and provider-free: the same trace and rules produce the same result. Start with a preset, 

## 星数曲线

```mermaid
xychart-beta
    title "rajudandigam/agent-inspect 星数(近 8 点)"
    x-axis ["2026-11-17", "2026-11-22", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 211 --> 224
    line [212, 213, 214, 215, 221, 222, 223, 223]
```

2026-11-17 212 → 2026-12-16 223（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `13e98bf499e4` · [字段定义](../../DATASET.md)*
