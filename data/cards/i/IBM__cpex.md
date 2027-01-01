# IBM/cpex

⭐ 18 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/IBM/cpex) · [官网](https://ibm.github.io/cpex/) · 组织维护

**AI agent 的策略执行运行时：拦截并管控每次能力调用**

CPEX 是一个策略执行运行时，充当 agent 与其调用的每项能力（工具、提示、资源、推理提供方、A2A 方法）之间的确定性引用监视器。使用 APL 策略语言按 route 定义执行管线：身份解析、外部 PDP 决策、凭据交换、插件调用、结果脱敏、污点传播与审计，分操作前/后两阶段确定性执行。支持跨操作的信息流跟踪与 OAuth 凭据委派策略化。提供 Rust、Python（PyO3）、Go（C FFI）三种 API，内建 JWT/OAuth/Cedar/CEL/OPA/Valkey/Vault 等组件，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在 agent 与工具/资源/推理提供方/A2A 方法之间充当确定性引用监视器
- APL 策略定义执行管线：身份解析、PDP 决策、凭据委派、脱敏、污点传播、审计
- 跨操作信息流跟踪，阻止 write-down 等跨调用攻击
- 提供 Rust/Python/Go 三种 API 与插件扩展机制

## 适用场景

- 为 agent 的工具调用与外部访问设置统一安全执行点
- 按调用者身份对同一请求产生不同脱敏/放行结果
- 在 agent 会话中跟踪敏感信息流并阻断外泄
- 将 OAuth 凭据交换与下游凭据校验纳入策略而非定制代码

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L18: CPEX is a policy enforcement runtime for AI agents.
> L20: It acts as a deterministic reference monitor between an agent and every capability it invokes: tools, prompts, reso
> L160: The project is designed as a reusable enforcement layer for agentic systems, integrating with AI gateways, agent f

## 星数曲线

```mermaid
xychart-beta
    title "IBM/cpex 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-31", "2027-01-01"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-12-13 16 → 2027-01-01 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3fd97235b78b` · [字段定义](../../DATASET.md)*
