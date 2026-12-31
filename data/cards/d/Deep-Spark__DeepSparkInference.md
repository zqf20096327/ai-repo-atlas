# Deep-Spark/DeepSparkInference

⭐ 38 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Deep-Spark/DeepSparkInference) · [官网](https://gitee.com/deep-spark/deepsparkinference) · 组织维护 · 中文 README

**面向天数智芯 GPU 的 350+ 推理模型示例库**

DeepSpark 开源社区的推理模型库，收录 350+ 个推理示例，覆盖大语言模型、多模态（视觉语言、图像/视频生成扩散模型）、计算机视觉（分类、检测、OCR、分割、姿态估计、跟踪）、NLP（PLM）、语音（识别与合成）及推荐系统。提供推理脚本、量化配置（FP16/INT8）与部署指导文档，既支持天数智芯自研推理引擎 IGIE（基于 TVM）与 ixRT，也适配 vLLM、Transformers、Diffusers、xDiT、FastDeploy、LMDeploy、TRT-LLM 等开源框架；按季度迭代，软件栈安装包与容器镜像需从天数开发者社区下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 350+ 推理示例，覆盖 LLM、多模态、CV、NLP、语音、推荐六大领域
- 支持自研引擎 IGIE 与 ixRT，含 INT8/FP16 量化与动态形状推理
- 适配 vLLM、TGI、LMDeploy、TRT-LLM 等主流推理框架
- 表格列出各模型对应引擎与 SDK 版本号

## 适用场景

- 在天数智芯 GPU 上部署大语言模型推理服务
- 查找某类 CV/OCR/ASR 模型在国产 GPU 上的推理脚本
- 按 SDK 版本核对模型的量化精度支持情况

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L12: `DeepSparkInference` 是 DeepSpark 开源社区的核心推理模型库，面向国产通用 GPU 生态，已沉淀 **350+ 个推理示例**，全面覆盖大语言模型（LLM）、多模态（视觉语言模型、图像/视频生成扩散模
> L14: `DeepSparkInference` 提供开箱即用的推理脚本、量化配置与部署指导文档，既支持天数智芯自研推理引擎 `IGIE` 与 `ixRT`，也广泛适配 `vLLM`、`Transformers`、`Diffusers`、
> L25: ## 模型库

## 星数曲线

```mermaid
xychart-beta
    title "Deep-Spark/DeepSparkInference 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-12-02 38 → 2026-12-31 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b23dc8d23e6b` · [字段定义](../../DATASET.md)*
