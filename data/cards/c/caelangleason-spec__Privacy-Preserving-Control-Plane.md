# caelangleason-spec/Privacy-Preserving-Control-Plane

⭐ 42 · Java · MIT · 推送 2026-12-15 · [GitHub](https://github.com/caelangleason-spec/Privacy-Preserving-Control-Plane) · 个人维护

**Java 库：云原生 ML 流水线的闭环控制面（预测扩缩/脱敏/发布治理/漂移检测）**

面向云原生分布式系统的控制面 Java 库，零运行时依赖（全部使用 JDK 内置）。包含四个机制：基于 Holt-Winters 三次指数平滑的预测式扩缩器（带阻尼与冷却守卫）、基于识别器与策略的 PII 脱敏管道（支持 HMAC-SHA256 令牌化、重叠消解）、模型上线前的 PromotionGate 治理（规则附原因、哈希链 EvidenceLog 审计）、基于 PSI 的漂移检测与基于 MAD 的异常监控。需 JDK 21+ 与 Maven 3.6.3+ 构建；不内置 transformer 识别后端与 Kubernetes 集成，均留作扩展点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预测式扩缩：Holt-Winters 三次指数平滑 + 安全系数/阻尼/非对称冷却三重守卫
- PII 脱敏支持 MASK/TOKENIZE/KEEP 策略，令牌为 HMAC-SHA256，跨记录可联接
- PromotionGate 规则返回失败原因，EvidenceLog 为哈希链，verify() 定位首个断点
- 漂移检测用 PSI（分位数分箱），异常检测用 MAD 而非 z-score

## 适用场景

- 对共享数据流水线做前瞻性容量扩缩而非被动响应
- 在数据处理入口对邮箱/电话/银行卡等 PII 做令牌化脱敏
- 为模型上线设置可审计的治理门禁与防篡改证据日志
- 监控生产模型输入分布漂移与异常尖峰

## 场景标签

`LLM 可观测性` `MLOps` · 领域:评测与运维

## 证据(README 行号)

> L3: A closed-loop control plane for cloud-native distributed systems: forecast-driven autoscaling, streaming-pipeline re
> L132: `PromotionGate` is a set of rules a model must satisfy before it reaches production
> L174: **No runtime dependencies.** Everything is JDK built-ins. A control plane that is itself a

## 星数曲线

```mermaid
xychart-beta
    title "caelangleason-spec/Privacy-Preserving-Control-Plane 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6 --> 45
    line [9, 33, 41, 42]
```

2026-12-17 9 → 2026-12-24 42（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `692858a46674` · [字段定义](../../DATASET.md)*
