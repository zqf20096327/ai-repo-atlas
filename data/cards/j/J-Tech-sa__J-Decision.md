# J-Tech-sa/J-Decision

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/J-Tech-sa/J-Decision) · [官网](https://starify.thej.sa/) · 组织维护

**企业级离线决策控制面：本地模型输出经校准、OOD 检测与合规拦截**

将兼容的本地模型（llama.cpp/vLLM/Ollama）或自带 J-Decision-4B 转为确定性、风险受限的决策引擎，完全离线运行。机制包括：单 token 校准决策（System-1 模式 0 输出 token）、共形预测选择性弃答（SAC/LAC）、隐藏态 OOD 流形检测、推理前执行的确定性合规规则（沙特 PDPL 第 29 条、ZATCA Phase-2 标签、NCA ECC-2:2024、OWASP 提示注入拦截），以及不确定案例向本地更大模型的级联升级。TypeScript + Python，声明零第三方运行时依赖。面向需要数据驻留与合规控制的中东双语企业场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 token 校准决策与共形预测弃答（SAC@1%/5%、LAC）
- 推理前确定性合规拦截：PDPL Art.29、ZATCA Tags 1..9、NCA ECC-2:2024
- 稀疏 JL + PCA 残差马氏距离的 OOD 流形检测
- 4B→12B/32B 本地级联，声明 0.0 B WAN 出网

## 适用场景

- 在沙特合规（PDPL/ZATCA）要求下做完全离线的双语决策网关
- 对本地模型输出做校准与不确定性弃答后再放行业务决策
- 在边缘 GPU（8GB 显存）上部署本地小模型并按需升级到大模型

## 场景标签

 · 领域:企业决策/AI 治理基础设施

## 证据(README 行号)

> L20: Generative models emit fluent text even when uncalibrated, off-distribution, or wrong. **`J-Decision`** turns any c
> L45:     Req["Structured Decision Request\n(context + boolean / choice / score questions)"] --> L0["Layer-0 Deterministi

## 星数曲线

```mermaid
xychart-beta
    title "J-Tech-sa/J-Decision 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-19"]
    y-axis "stars" 2 --> 21
    line [3, 14, 18, 19, 20, 20]
```

2026-12-07 3 → 2026-12-19 20（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6c1e0b3d72b8` · [字段定义](../../DATASET.md)*
