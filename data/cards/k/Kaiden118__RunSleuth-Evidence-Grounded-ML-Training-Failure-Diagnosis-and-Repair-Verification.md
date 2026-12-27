# Kaiden118/RunSleuth-Evidence-Grounded-ML-Training-Failure-Diagnosis-and-Repair-Verification

⭐ 29 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Kaiden118/RunSleuth-Evidence-Grounded-ML-Training-Failure-Diagnosis-and-Repair-Verification) · 个人维护

**核验 LLM agent 关于训练代码与模型声明的研究基准**

RunSleuth 是一个证据驱动的评测框架：一方面审计 agent 构建的医学图像分类器声明是否被证据支持（通过封存数据域、三种证据表与 LLM 审计员判定）；另一方面核验 agent 对训练代码故障修复的正确性，通过隐藏行为测试、指标门与探针运行输出 accept/review/reject。面向 ML 研究者与 agent 评测者，提供 claims_task、candidates 等模块与基准数据集（Camelyon17-WILDS、HAM10000）。作者标注结果为初步，待盲审。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Claim Audit：封存数据域（9 个 world）对 agent 声明打分
- Repair Verification：182 个隐藏行为测试标签核验 agent 修复
- 多验证器对比：metric gate、RunSleuth v1/v2 与 LLM reviewer
- 训练运行故障诊断：9 种故障签名（如优化器未 step、train/eval 归一化不一致）

## 适用场景

- 评测 LLM agent 修复训练代码的可靠性
- 检验 agent 报告的模型性能声明是否被证据支持
- 构建训练故障诊断的对照实验

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: RunSleuth checks what LLM agents claim about the training code and the models they
> L98: |Agents|Gemini 3.5 Flash-Lite, GPT-6.1 Sol, DeepSeek V4.1 Flash, Muse Spark 1.3 and Qwen3.8-27B, at provider defaul
> L101: |Protocol|Verifiers, hidden tests and analysis were frozen on 2026-10-23, before the first test candidate (`freeze

## 星数曲线

```mermaid
xychart-beta
    title "Kaiden118/RunSleuth-Evidence-Grounded-ML-Training-Failure-Diagnosis-and-Repair-Verification 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-27"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-28 28 → 2026-12-27 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `da277462e295` · [字段定义](../../DATASET.md)*
