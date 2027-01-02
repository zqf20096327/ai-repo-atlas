# Zoe4370/TransInterp

⭐ 30 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Zoe4370/TransInterp) · 个人维护

**给机制可解释性研究者：可验证可复现的激活修补实验工具**

Python 库与 CLI，用于运行因果可解释性实验：提供四种诊断 regime（fixed_offset/variable_offset/adversarial_distractor/compositional）、DCMI 指标与冗余扫描，对模型内部做均值消融与激活修补。每次运行产出含 SHA-256 摘要的内容寻址 bundle，支持容差重放验证。内置对抗式 LLM 审计 council：模型只看观测证据提出假设，本地引擎执行干预并按 CPE 打分。通过 transformers 适配器可对任意因果 LM 做 head 级干预；模型目录覆盖 17 个 provider、55 个模型，含零预算免费档配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种诊断 regime 与 DCMI 指标分离模式与机制
- SHA-256 内容寻址 bundle + 容差重放验证
- LLM council 假设被执行干预并按 CPE 打分
- 适配器支持 transformers 可加载的任意因果 LM

## 适用场景

- 验证某个 induction head 是否真的承担功能
- 多 seed 基准实验并保证结果可复现重放
- 让多个 LLM 提出机制假设后用因果干预检验

## 场景标签

`科研工具` `模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Verifiable causal interpretability.** Run an experiment, intervene on the
> L36: ## What it does
> L103: ## The model catalogue

## 星数曲线

```mermaid
xychart-beta
    title "Zoe4370/TransInterp 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 31
    line [13, 16, 20, 21, 22, 26, 27, 28, 30, 30]
```

2026-12-18 13 → 2027-01-02 30（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `106cb8a4f334` · [字段定义](../../DATASET.md)*
