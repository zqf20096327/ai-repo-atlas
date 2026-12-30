# zai-org/GLM-5

⭐ 7,573 · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/zai-org/GLM-5) · [官网](https://z.ai/blog/glm-5.4) · 组织维护 · 中文 README

**GLM-5 系列开源模型家族：面向代码与长程 agentic 任务**

GLM-5 系列开源权重模型家族官方仓库，收录 GLM-5/5.1/5.2/5.3/5.3-Flash/5.4 等版本，参数规模 320B-744B（激活 18B-40B），提供 BF16/FP8/MXFP8 精度，下载渠道为 Hugging Face 与 ModelScope。README 介绍各版本架构改动（Loop Transformer、稀疏/线性混合注意力、DSA、IndexShare、MTP）与基准结果，列出本地部署框架（SGLang、vLLM、Transformers、KTransformers、Unsloth、TokenSpeed）、微调框架（Slime、ms-swift）、reasoning_effort 参数用法与 Ascend NPU 部署说明，附技术报告引用。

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

- 13 个版本权重下载（Hugging Face / ModelScope），覆盖 BF16/FP8/MXFP8
- 支持 SGLang、vLLM、Transformers、KTransformers、Unsloth、TokenSpeed 部署
- GLM-5.3-Flash 采用稀疏与线性注意力混合架构降低长上下文服务成本
- 支持 Slime 与 ms-swift 微调（SFT、PPO、GRPO）

## 适用场景

- 下载开源权重自行部署 GLM 系列模型
- 搭建代码生成与长程 agentic 应用
- 对模型进行 SFT/PPO/GRPO 后训练
- 在 Ascend NPU 平台部署推理

## 场景标签

`代码生成` `微调` `强化学习` · 领域:编码与开发

## 证据(README 行号)

> L78: ## Download Model
> L96: ## Serve GLM-5 Series Models Locally
> L15: GLM-5.4 is our first flagship model built on the Loop Transformer architecture, reaching intelligence levels compar

## 星数曲线

```mermaid
xychart-beta
    title "zai-org/GLM-5 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 7496 --> 7580
    line [7505, 7503, 7511, 7513, 7512, 7509, 7512, 7509, 7517, 7519, 7520, 7524, 7527, 7523, 7528, 7529, 7530, 7531, 7536, 7539, 7542, 7552, 7557, 7559, 7562, 7573]
```

2026-12-01 7,505 → 2026-12-30 7,573（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6b4d4eef98a5` · [字段定义](../../DATASET.md)*
