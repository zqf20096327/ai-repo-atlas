# framerslab/agentos

⭐ 696 · TypeScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/framerslab/agentos) · [官网](https://docs.agentos.sh) · 组织维护

**TypeScript AI agent 运行时：持久记忆、多智能体编排与运行时工具生成**

面向 TypeScript 开发者的开源 AI agent 运行时，要求 Node.js 22+，通过 npm 安装。提供带认知记忆（衰减、混合检索、图 RAG、本地重排序）、HEXACO 人格、SOUL.md 工作区的持久会话 agent（GMI），7 种多智能体编排策略，QuickJS WASM 沙箱中的运行时工具生成，流式 guardrails，语音/电话与频道适配。接入 15 个 LLM 提供商，跨平台 SQL 存储，带开源基准 harness 与 Workbench 调试面板。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 认知记忆：8 种神经科学机制、Stacked GraphRAG 与本地 cross-encoder 重排序
- agency() 多智能体团队 7 种策略，支持 HITL 审批门与运行时专家生成
- forge_tool 在 QuickJS WASM 沙箱中生成、测试并验证工具，可导出 SKILL.md
- agentos-bench 开源记忆评测 harness（LongMemEval-S 85.6% / M 70.2%）

## 适用场景

- 构建需要跨会话长期记忆的对话 agent
- 编排多智能体团队（顺序/辩论/层级等策略）执行复杂任务
- 接入语音、电话及 Telegram/Discord/Slack 等频道
- 为生产环境加 guardrails、追踪与成本控制

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Open-source TypeScript runtime for AI agents that remember across sessions, adapt personality and mood, orchestrat
> L19: - **Full Production Runtime:** **15** LLM providers, **7** multi-agent orchestration strategies, `QuickJS` WASM run

## 星数曲线

```mermaid
xychart-beta
    title "framerslab/agentos 星数(近 10 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14"]
    y-axis "stars" 688 --> 697
    line [689, 690, 691, 693, 692, 693, 694, 695, 696, 696]
```

2026-11-15 689 → 2026-12-14 696（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `6fa22e1fc7c6` · [字段定义](../../DATASET.md)*
