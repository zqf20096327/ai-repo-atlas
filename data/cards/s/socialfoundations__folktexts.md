# socialfoundations/folktexts

⭐ 30 · Jupyter Notebook · MIT · 推送 2026-12-27 · [GitHub](https://github.com/socialfoundations/folktexts) · [官网](https://socialfoundations.github.io/folktexts/) · 组织维护

**在真实调查数据上评测 LLM 不确定性/校准/公平性的基准工具箱**

folktexts 提供 ACS（美国社区调查）任务问答数据集与评测框架：将 folktables 的表格预测任务转译为自然语言问答，提取 LLM 生成风险分数并与真实结果比对，计算不确定性、校准、准确率与公平性指标。支持 vLLM/transformers/网页 API 三种推理后端、链式思维提示、后处理二值化阈值拟合，预渲染数据集发布于 Hugging Face。默认本地推理路径需 CUDA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 ACS 调查数据的预定义 Q&A 基准任务，源自 folktables 的表格预测任务
- 三种统一 .predict_proba 接口的后端：vLLM、HuggingFace transformers、litellm 网页 API
- 支持链式思维提示与 Qwen3 thinking 模式，从生成文本经正则提取概率
- 预渲染数据集可直接从 Hugging Face 加载，无需自行运行打分管线

## 适用场景

- 基准测试自己的 LLM 在个人结果预测任务上的不确定性
- 评测模型在调查数据任务上的公平性与校准指标
- 直接下载现成 ACS 问答数据集做自定义统计分析

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: Folktexts provides a suite of Q&A datasets for evaluating **uncertainty**, **calibration**, **accuracy** and **fair
> L94: `VLLMClassifier`, `TransformersLLMClassifier`, and `WebAPILLMClassifier` all expose the
> L115: `Benchmark.make_benchmark`. The backend is autodetected from the model handle

## 星数曲线

```mermaid
xychart-beta
    title "socialfoundations/folktexts 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-12-03 30 → 2027-01-02 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5cc594ae9132` · [字段定义](../../DATASET.md)*
