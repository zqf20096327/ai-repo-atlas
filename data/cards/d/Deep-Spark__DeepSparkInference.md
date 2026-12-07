# Deep-Spark/DeepSparkInference

⭐ 38 · Python · Apache-2.0 · 推送 2026-11-19 · [GitHub](https://github.com/Deep-Spark/DeepSparkInference) · [官网](https://gitee.com/deep-spark/deepsparkinference) · 组织维护 · 中文 README

**面向国产 GPU 的推理模型库：提供各领域模型的推理示例**

DeepSpark 开源社区的推理模型库，2024 年 3 月开源，一期收录 48 个推理模型示例，涵盖计算机视觉、自然语言处理、语音识别等领域，后扩展至大语言模型、多模态、推荐系统等类别。模型提供在国产推理引擎 IGIE（基于 TVM）或 ixRT（天数智芯自研）下运行的推理示例和指导文档，部分模型提供基于智铠 100 GPU 的评测结果。按季度版本更新，软件栈与容器镜像需前往天数开发者社区获取。数据集仅提供下载与预处理脚本，基于其训练的模型仅限非商业研究和教育用途。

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

- 收录小模型与大模型共约 300 个推理示例，覆盖 CV/NLP/语音/多模态等领域
- 提供国产推理引擎 IGIE 与 ixRT 下的运行示例与指导文档
- 部分模型提供基于智铠 100 GPU 的评测结果
- LLM 部分覆盖 vLLM、TGI、LMDeploy、TRT-LLM 等多种推理框架

## 适用场景

- 在天数智芯国产 GPU 上部署和运行各类推理模型
- 查找某类模型在 IGIE/ixRT 引擎下的推理示例与文档
- 为 FP16/INT8 精度推理做模型适配参考

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: `DeepSparkInference`推理模型库作为 DeepSpark 开源社区的核心项目，于 2024 年 3 月正式开源，一期甄选了 48 个推理模型示例，涵盖计算机视觉，自然语言处理，语音识别等领域，后续将逐步拓展更多 
> L14: `DeepSparkInference`中的模型提供了在国产推理引擎`IGIE`或`ixRT`下运行的推理示例和指导文档，部分模型提供了基于国产通用 GPU 智铠 100 的评测结果。

## 星数曲线

```mermaid
xychart-beta
    title "Deep-Spark/DeepSparkInference 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-23", "2026-12-07"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-11-07 36 → 2026-12-07 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2212c40544ab` · [字段定义](../../DATASET.md)*
