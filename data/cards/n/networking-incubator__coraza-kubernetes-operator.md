# networking-incubator/coraza-kubernetes-operator

⭐ 25 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/networking-incubator/coraza-kubernetes-operator) · 组织维护

**为 Kubernetes Gateways 提供声明式 WAF 管理的运维器**

Coraza Kubernetes Operator 通过 CRD 对 Kubernetes 集群上的 Web 应用防火墙做声明式管理：用户以 Engine API 部署绑定到 Gateway 的防火墙引擎，以 RuleSet/RuleSource/RuleData API 管理 SecLang 规则与数据文件，operator 校验并组装配置后经 Envoy ECDS 下发，更新无需重启 Gateway Pod。防火墙引擎使用 Coraza，兼容 ModSecurity Seclang，当前支持 Istio ingress Gateway 与 WASM 两种集成方式，运行于 Kubernetes v1.32+ 与 OpenShift v4.20+，项目本身不打包规则。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Engine/RuleSet/RuleSource/RuleData 四组 CRD 声明式管理 WAF 与规则
- 通过 Envoy ECDS 下发配置，更新不重启 Gateway Pod
- 兼容 ModSecurity Seclang 规则
- 支持 Istio ingress Gateway 与 WASM 部署两种集成

## 适用场景

- 在 Kubernetes Gateway API 入口处附加 WAF 防护
- 用声明式 CRD 统一管理多集群防火墙规则
- 为 Istio 网关接入 Coraza WAF 而不重启 Pod

## 场景标签

 · 领域:云原生/网络安全

## 证据(README 行号)

> L14: The Coraza Kubernetes Operator (CKO) enables declarative management of [Web
> L60: `Engine` resources select a `RuleSet` and attach the Coraza WAF to a `Gateway`.

## 星数曲线

```mermaid
xychart-beta
    title "networking-incubator/coraza-kubernetes-operator 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-24"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 24, 25, 25]
```

2026-11-25 23 → 2026-12-24 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `4a2bd610ab62` · [字段定义](../../DATASET.md)*
