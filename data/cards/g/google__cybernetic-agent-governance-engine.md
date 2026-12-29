# google/cybernetic-agent-governance-engine

⭐ 79 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/google/cybernetic-agent-governance-engine) · 组织维护

**AI agent 运行时治理控制平面：拦截每次工具调用并签发可验证凭据**

位于 agent 与其实际可执行动作之间的运行时控制平面：所有工具调用、花费与执行动作经确定性策略管线判定 ALLOW/DENY/DEFER/REQUIRE_APPROVAL，并写入哈希链签名的防篡改凭据。以参考架构形式提供，不绑定特定 agent 框架、模型提供方或云；默认全部判定层级确定性运行、无需模型参与，LLM critic 为可选项。策略格式可直接摄入 Microsoft ACS、AAIF、OSCAL 等既有规范。部署路径为 Docker Compose 或 infra/ 下的 Terraform；finance 域标记为 production，healthcare 与 physical_ai 为 stub。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次使用的非对称签名路由封印（routing seal）控制执行路径
- 哈希链证据流可被独立验证工具离线核验，无需引入本仓库代码
- 支持摄入 Microsoft ACS、Linux Foundation AAIF、NIST OSCAL 等策略格式
- 三域插件架构：finance 为 production，healthcare/physical_ai 为 stub

## 适用场景

- 为执行高风险动作的 agent 加上预算与安全硬限制
- 对 agent 的每次工具调用留存的签名审计凭据
- 在金融交易场景按 FTRA 注册表拦截不可逆动作
- 将治理 trace 重放到形式模型做机器验证的一致性检查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: A runtime control plane that sits between an AI agent and the things it can actually do. Every tool call, spend, and
> L5: CAGE is domain-agnostic infrastructure. It makes no assumptions about what your agent does, and it does not require 

## 星数曲线

```mermaid
xychart-beta
    title "google/cybernetic-agent-governance-engine 星数(近 14 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 56 --> 81
    line [58, 59, 61, 60, 61, 62, 65, 66, 68, 72, 76, 77, 79, 79]
```

2026-11-30 58 → 2026-12-29 79（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `deaceab31987` · [字段定义](../../DATASET.md)*
