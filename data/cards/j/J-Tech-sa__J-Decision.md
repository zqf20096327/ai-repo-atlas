# J-Tech-sa/J-Decision

⭐ 19 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/J-Tech-sa/J-Decision) · [官网](https://starify.thej.sa/) · 组织维护

**本地开源权重大模型的 EN/AR 双语校准决策网关 SDK**

把兼容的本地开源权重模型（llama.cpp/vLLM/Ollama 运行时上的 ALLaM、Jais、Gemma、Phi、Mistral 或自带 J-Decision-4B）封装为输出 0 token 的校准决策引擎：一层确定性规则（沙特 PDPL 第29条、ZATCA 标签、NCA ECC）做硬拦截，温度缩放与共形集合（LAC/Bonferroni LTT）给出误差上限与弃权，并用 Mahalanobis 白化做分布外检测。提供 TypeScript 与 stdlib Python SDK、CLI demo、GHCR 容器与 CPU/Vulkan/CUDA 二进制，零第三方运行时依赖、默认零外网出站。Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次推理输出单 token 决策（0 输出 token），带共形误差上限与安全弃权
- 分布外检测：Layer-23 隐状态经 pca_residual 白化 Mahalanobis 投影后弃权
- 内置沙特 PDPL/ZATCA/NCA 法定门禁与离线 FIPS 204 审计验证
- 本地分级级联：4B 边缘模型自动处理，超限升级到 12B/32B 本地模型

## 适用场景

- 受监管的阿拉伯语/英语业务需要在本地做带误差上限的自动决策
- 高并发路由场景用本地 4B+32B 级联替代云端决策 API
- 需要 PII 脱敏、数据驻留与防篡改审计留痕的部署

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Turn any compatible open-weight model — including regional Arabic sovereign models like `HUMAIN`'s `ALLaM-7B` and
> L37: |**Overconfident AI guesses silently trigger bad actions** with no mathematical error ceiling|**Guaranteed Error Ca

## 星数曲线

```mermaid
xychart-beta
    title "J-Tech-sa/J-Decision 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-26", "2027-01-02"]
    y-axis "stars" 2 --> 21
    line [3, 14, 18, 19, 20, 19, 19]
```

2026-12-07 3 → 2027-01-02 19（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b3f0949c2229` · [字段定义](../../DATASET.md)*
