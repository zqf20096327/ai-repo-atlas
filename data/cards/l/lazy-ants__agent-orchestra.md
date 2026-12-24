# lazy-ants/agent-orchestra

⭐ 3 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/lazy-ants/agent-orchestra) · 组织维护

**TypeScript LLM agent 编排模式库：序列/并行/路由/评估/监督五模式**

零运行时依赖的 TypeScript 库，提供五种 LLM agent 编排模式：sequence、parallel/fanOut、router、evaluatorOptimizer、supervisor，配套 gate 校验、硬预算（步数/token/时间）、guardrail 否决与脱敏、重试、取消与内存内 trace。所有编排逻辑可离线针对脚本化 MockLLM 测试，无需 API key；通过 openAICompatible 接入任何 /chat/completions 协议服务。明确定位为库而非平台：无持久化、无恢复、无流式、无队列，API 处于 pre-1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五种编排模式经统一 Step 接口自由嵌套
- supervisor 带硬预算（steps/tokens/时间）与三处 guardrail 否决/脱敏
- MockLLM 脚本化离线测试编排逻辑，无需 API key
- createTracer 记录嵌套 span，formatTrace/summarizeTrace 输出统计

## 适用场景

- 把客服工单按类别路由到不同专家 agent
- 为多步 agent 流程加上预算上限与人工审批 guardrail
- 在无 API key 的离线环境中测试编排逻辑

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6: Composable orchestration patterns for LLM agents, in TypeScript with no runtime dependencies.
> L13: sequence · parallel / fanOut · router · evaluatorOptimizer · supervisor
> L182: |**Providers**|One method: `llm.complete(request)`. `openAICompatible` talks to any server that speaks the common 

## 星数曲线

```mermaid
xychart-beta
    title "lazy-ants/agent-orchestra 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7674776f6659` · [字段定义](../../DATASET.md)*
