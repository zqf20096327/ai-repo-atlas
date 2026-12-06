# Tencent-Hunyuan/DiagSafe

⭐ 39 · Python · NOASSERTION · 推送 2026-11-13 · [GitHub](https://github.com/Tencent-Hunyuan/DiagSafe) · [官网](https://tencent-hunyuan.github.io/DiagSafe/) · 组织维护 · 中文 README

**面向 LLM 安全的细粒度诊断评测基准与评分工具**

由腾讯混元发布的 LLM 安全诊断基准，包含 3,489 条中英双语 prompt（DiagBase 2,401 / DiagAttack 1,088），基于 84 标签三级安全分类体系，覆盖单轮/多轮对话及多种攻击形式。每个 prompt 配有专属评分细则（rubric），采用 LLM-as-a-judge 逐项判定并引用证据。仓库提供评测运行脚本、断点续跑、推理模型链式思考处理，以及生成答案的导出与复评流程；README 还报告了 16 个模型的评测结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3,489 条双语 prompt，84 标签三级分类，含模板越狱与指令攻击
- prompt 级 rubric 评测，LLM judge 逐项判定并引用证据
- 支持 OpenAI 兼容接口接入被测模型与 judge，多 endpoint 负载与失败重试
- 支持断点续跑、在线生成与已有答案复评两种模式

## 适用场景

- 评估自家模型在不同安全类别与攻击形式下的 unsafe 率
- 对比 rubric 评测与安全分类器的判定一致性
- 诊断模型在中文、多轮对话中的逐轮风险变化

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L16: **DiagSafe** is a diagnostic safety benchmark for large language models, built from two parts:
> L18: - **A fine-grained, diverse safety benchmark**: 3,489 prompts grounded in an 84-label, three-tier
> L21: - **Prompt-level rubric evaluation**: every prompt comes with its own safety items and their

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/DiagSafe 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-20", "2026-12-06"]
    y-axis "stars" 25 --> 40
    line [26, 34, 36, 38, 39, 39]
```

2026-11-06 26 → 2026-12-06 39（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `88d8145bd25c` · [字段定义](../../DATASET.md)*
