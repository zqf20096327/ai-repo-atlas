# Tencent-Hunyuan/Hunyuan-MT

⭐ 727 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Tencent-Hunyuan/Hunyuan-MT) · 组织维护 · 中文 README

**面向开发者的7B机器翻译模型，支持33种语言互译**

腾讯混元开源的翻译模型集合：Hunyuan-MT-7B 用于将源文本翻译为目标语言，Hunyuan-MT-Chimera-7B 作为集成模型对多个翻译输出进行融合精修。支持含中国五种少数民族语言在内的33种语言互译，提供 BF16 与 fp8/int8/int4 量化版本。README 给出 transformers 推理代码、推荐采样参数、prompt 模板，以及通过 TensorRT-LLM、vLLM、SGLang 部署 API 服务的流程，并说明基于 LLaMA-Factory 的微调训练方法。另已开源 HY-MT1.5 系列并迁移至新仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持33种语言互译，含中国五种少数民族语言
- 提供翻译模型与多译本集成精修模型两类
- 提供 fp8/int8/int4 量化版本
- 给出 TensorRT-LLM/vLLM/SGLang 部署与 LLaMA-Factory 微调流程

## 适用场景

- 将文本在33种支持语言之间进行互译
- 部署本地翻译 API 服务供应用调用
- 用自有平行语料微调翻译模型
- 对多个候选译文做集成精修

## 场景标签

`微调` `推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L14: The Hunyuan-MT comprises a translation model, Hunyuan-MT-7B, and an ensemble model, Hunyuan-MT-Chimera. The transla
> L105: outputs = model.generate(tokenized_chat.to(model.device), max_new_tokens=2048)
> L256: ### vLLM

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/Hunyuan-MT 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-22", "2026-12-26", "2027-01-01"]
    y-axis "stars" 725 --> 729
    line [727, 728, 727, 726, 727, 726, 727, 727]
```

2026-12-02 727 → 2027-01-01 727（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `eda248744bfc` · [字段定义](../../DATASET.md)*
