# jagmarques/asqav-sdk

⭐ 598 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/jagmarques/asqav-sdk) · [官网](https://asqav.com) · 组织维护

**给 AI Agent 行为生成可验证合规回执的 SDK**

asqav.com 的客户端 SDK（Python 与 TypeScript）：为每次 agent 动作签发带签名的哈希链合规回执，采用 ML-DSA-65（FIPS 204）后量子签名、独立见证时间戳，任何持有者可离线核验而无需注册账号。提供策略执行、审计追踪与 agent 间互签机制；适配器覆盖 OpenAI、Anthropic、LangChain、CrewAI 等多种框架。客户端源码采用 Elastic License 2.0，验证器为 Apache-2.0，签名服务为商业服务，分 Free/Pro/Enterprise 三档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次 agent 动作签发 ML-DSA-65（FIPS 204）签名、哈希链式合规回执
- 回执可离线验证，无需 Asqav 账号
- 覆盖 OpenAI/Anthropic/LangChain/CrewAI 等框架的适配器与五类捕获等级
- agent 间调用双方互留回执并绑定对方字节

## 适用场景

- 为 agent 系统生成可交给审计方/监管方的行为证据
- 按 EU AI Act、DORA 等合规要求留存 agent 审计追踪
- agent 间调用时核验对方回执后再执行

## 场景标签

 · 领域:AI Agent 治理/合规

## 证据(README 行号)

> L6: Client SDKs for asqav.com, the evidence layer for AI agents.
> L8: Every agent action gets a signed, hash-chained **compliance receipt**: ML-DSA-65 (FIPS 204,
> L12: Source-available client SDK under Elastic License 2.0; open verifier and conformance vectors under Apache-2.0; comm

## 星数曲线

```mermaid
xychart-beta
    title "jagmarques/asqav-sdk 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 500 --> 599
    line [508, 511, 514, 516, 522, 526, 527, 523, 516, 517, 516, 518, 526, 534, 539, 543, 548, 556, 566, 574, 575, 579, 577, 579, 584, 591]
```

2026-11-25 508 → 2026-12-24 591（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cce7c1b84088` · [字段定义](../../DATASET.md)*
