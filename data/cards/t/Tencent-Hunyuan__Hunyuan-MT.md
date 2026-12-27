# Tencent-Hunyuan/Hunyuan-MT

⭐ 727 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Tencent-Hunyuan/Hunyuan-MT) · 组织维护 · 中文 README

**腾讯混元 7B 开源翻译模型：33 种语言互译与翻译集成**

Hunyuan-MT 包含翻译模型 Hunyuan-MT-7B 与集成模型 Hunyuan-MT-Chimera，前者将源文本翻译为目标语言，后者对多个翻译输出进行集成生成最终译文，支持包括中国五种少数民族语言在内的 33 种语言互译。README 提供 transformers 推理示例、中/英翻译 prompt 模板、基于 LLaMA-Factory 的微调数据格式与训练命令，以及 vLLM、TensorRT-LLM、SGLang 的部署方式与量化模型（fp8/int8/int4）部署说明。新版本 HY-MT1.5 已迁移至新仓库。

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

- Hunyuan-MT-7B 翻译模型与 Hunyuan-MT-Chimera 集成模型
- 支持含中国五种少数民族语言在内的 33 种语言互译
- 提供 transformers 推理、LLaMA-Factory 微调、vLLM/TRT-LLM/SGLang 部署
- 提供 fp8/int8/int4 量化模型的部署流程

## 适用场景

- 需要中英及多语言之间的文本互译
- 用自有平行语料微调定制翻译模型
- 通过 OpenAI 兼容 API 服务部署翻译模型
- 对多个候选译文做集成精修

## 场景标签

`AI 写作` `微调` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L14: The Hunyuan-MT comprises a translation model, Hunyuan-MT-7B, and an ensemble model, Hunyuan-MT-Chimera. The transla
> L78: ### Use with transformers

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/Hunyuan-MT 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 725 --> 729
    line [727, 728, 727, 726, 727, 726, 727, 727]
```

2026-11-28 727 → 2026-12-27 727（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `61ec3e5cee21` · [字段定义](../../DATASET.md)*
