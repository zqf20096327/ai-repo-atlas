# OMD-123/agent-loop-guard

⭐ 17 · TypeScript · MIT · 推送 2026-11-17 · [GitHub](https://github.com/OMD-123/agent-loop-guard) · [官网](https://github.com/OMD-123/agent-loop-guard#readme) · 个人维护

**给 AI agent 的零依赖防护栏库：拦截死循环、注入与幻觉**

TypeScript 编写的确定性安全代理层，插在 agent 与工具之间：对每个待执行步骤跑可组合的检查器流水线，返回放行/拦截决策。内置 6 种检查器（循环检测、提示注入扫描、工具白名单与调用频次、幻觉矛盾标记、token 预算、自定义业务谓词），支持 enforce/monitor 双模式、熔断器、可注入时钟的确定性测试与有界历史内存。零运行时依赖，~7 KB，ESM/CJS 双格式，运行于 Node 18+ 及 Bun/Deno/edge。幻觉检查为启发式，README 自述不应作为唯一安全网。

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

- 6 种可组合检查器：循环、注入、工具策略、幻觉、token 预算、业务规则
- 零运行时依赖，~7 KB minzipped，ESM+CJS 双格式
- enforce/monitor 双模式与 closed→open→half-open 熔断器
- 可注入 ManualClock 实现时间相关行为的确定性测试

## 适用场景

- 给自主 agent 加死循环与预算熔断，防止 API 账单失控
- 在工具结果进入模型前扫描提示注入内容
- 按白名单限制 agent 可调用的工具及调用频次
- 以 monitor 模式先记录违规再逐步收紧策略

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L27: `agent-loop-guard-js` is a **deterministic safety proxy**: it sits between your agent and its tools, evaluates ever
> L30: - **Provider-agnostic** — no OpenAI, Anthropic or LangChain imports.

## 星数曲线

```mermaid
xychart-beta
    title "OMD-123/agent-loop-guard 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 14 --> 18
    line [15, 17, 17]
```

2026-12-04 15 → 2027-01-02 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cfcb9d2f8374` · [字段定义](../../DATASET.md)*
