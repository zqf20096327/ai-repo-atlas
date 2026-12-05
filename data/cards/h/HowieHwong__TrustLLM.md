# HowieHwong/TrustLLM

⭐ 637 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/HowieHwong/TrustLLM) · [官网](https://trustllmbenchmark.github.io/TrustLLM-Website/) · 个人维护

**LLM 可信度评估工具包，六维度基准测试**

TrustLLM 是开源研究工具包，用于从六个维度（真实性、安全性、公平性、鲁棒性、隐私、伦理）评估大语言模型的可信度。提供 Python/CLI 两种使用方式，支持通过 API 生成或加载本地权重（Transformers 因果语言模型，CPU/CUDA/MPS 设备）运行 ICML 2024 基准；评分流水线按任务使用规则、分类器、嵌入或 API judge，输出 scores.json 与 HTML 报告。0.4 版生成引擎归档于 legacy，新运行不自动等价于原论文设置。代码 MIT 许可，数据集条款归原来源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六维度可信度评估：Truthfulness/Safety/Fairness/Robustness/Privacy/Ethics
- 支持 API 生成与本地权重两种后端，含 --resume 断点续跑与逐样本 checkpoint
- 评分方式按任务区分：规则、下载分类器、嵌入或 API judge
- 被 AI safety 报告、NIST、美国国家实验室等多项外部文献引用使用

## 适用场景

- 对本地部署的开源模型跑可信度基准测试
- 通过兼容 API 评估自用模型服务的安全性表现
- 科研论文中引用并复现 ICML 2024 基准

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: TrustLLM is an open research toolkit for evaluating the trustworthiness of large language models across **six dimen
> L20: Automating evaluations with an AI agent? See the agent integration guide for CLI/Python orchestration and JSON resu
> L103: Replace the path with your **full-run** output directory. Scores are written to `scores.json` and `scores.html`; i

## 星数曲线

```mermaid
xychart-beta
    title "HowieHwong/TrustLLM 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-21", "2026-12-03", "2026-12-05"]
    y-axis "stars" 631 --> 638
    line [634, 632, 635, 636, 635, 637, 637]
```

2026-11-02 634 → 2026-12-05 637（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c41790432421` · [字段定义](../../DATASET.md)*
