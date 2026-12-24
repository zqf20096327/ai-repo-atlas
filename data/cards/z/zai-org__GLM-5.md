# zai-org/GLM-5

⭐ 7,542 · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/zai-org/GLM-5) · [官网](https://z.ai/blog/glm-5.4) · 组织维护 · 中文 README

**智谱开源 GLM-5 系列大模型家族：面向代码与长程任务**

GLM-5 团队的开源模型家族页面，收录 GLM-5.4、5.3/5.3-Flash、5.2、5.1、5 等多个版本，定位为编码与长程 agentic 任务模型，采用 Loop Transformer、稀疏注意力、DSA 等架构并给出各版本参数量（744B-A40B / 320B-A18B）。提供 Hugging Face 与 ModelScope 下载链接（FP8/BF16），并列出 SGLang、vLLM、Transformers、KTransformers、Unsloth 等本地部署框架入口，以及 Slime、ms-swift 微调框架。API 服务经由 Z.ai 平台提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多版本开源权重下载：Hugging Face 与 ModelScope，FP8/BF16 精度可选
- 支持 SGLang、vLLM、Transformers、KTransformers、Unsloth 等本地部署框架
- 支持 Slime（RL）与 ms-swift（SFT/PPO/GRPO）微调
- 1M token 上下文版本与 reasoning_effort 思考预算参数

## 适用场景

- 下载开源权重并本地部署 GLM-5 系列模型做推理
- 用 ms-swift/Slime 对模型做 SFT 或强化学习微调
- 长程 agent 编码任务的模型选型

## 场景标签

 · 领域:大语言模型

## 证据(README 行号)

> L1: # GLM-5 Open-Source Model Family
> L95: ## Serve GLM-5 Series Models Locally
> L64: We are launching GLM-5, targeting complex systems engineering and long-horizon agentic tasks. Scaling is still one 

## 星数曲线

```mermaid
xychart-beta
    title "zai-org/GLM-5 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7476 --> 7548
    line [7482, 7494, 7497, 7500, 7505, 7503, 7511, 7513, 7512, 7509, 7512, 7509, 7517, 7519, 7520, 7524, 7527, 7523, 7528, 7529, 7530, 7531, 7536, 7539, 7542]
```

2026-11-25 7,482 → 2026-12-24 7,542（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `49af695f84fd` · [字段定义](../../DATASET.md)*
