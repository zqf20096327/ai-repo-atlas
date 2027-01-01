# Tencent-Hunyuan/Hy-MT3

⭐ 259 · Python · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/Tencent-Hunyuan/Hy-MT3) · 组织维护 · 中文 README

**腾讯混元第三代多语言翻译模型：102 种语言的开发者翻译模型**

腾讯混元多语言翻译模型家族第三代，提供 1.8B、7B、30B-A3B（MoE）三个规格，语言覆盖扩展至 102 种。模型可按默认翻译、术语约束、风格控制、个性化、分隔符保留、结构化数据翻译等指令模板调用；README 提供 transformers、vLLM、SGLang、llama.cpp 四种推理/部署路径及推荐采样参数，并附完整训练管线（全参/LoRA 微调、DeepSpeed、LLaMA-Factory 集成）。同时开源 TransRubric 译文评测套件与 AngelSlim 量化工具；不含默认 system_prompt。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1.8B / 7B / 30B-A3B（MoE，3B 激活参数）三档规格，支持 102 种语言
- 提供 transformers、vLLM、SGLang、llama.cpp 四条推理部署路径
- 附术语、风格、个性化、分隔符保留、结构化数据等翻译指令模板
- 开源 TransRubric rubric 式译文质量评测套件与 AngelSlim 量化工具

## 适用场景

- 集成到应用管线做 102 种语言的文本翻译
- 游戏本地化场景按术语与占位符约束批量翻译
- 基于 LoRA/全参微调训练自有翻译模型
- 用 TransRubric 做细粒度译文质量评估

## 场景标签

`模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L13: Hy-MT3 is the third generation of the Tencent Hy multilingual translation model family. It includes three model siz
> L75: ## Inference and Deployment
> L99: transformers>=5.6.0

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/Hy-MT3 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 137 --> 270
    line [148, 158, 166, 174, 180, 183, 186, 214, 216, 218, 220, 223, 228, 232, 233, 237, 239, 241, 242, 245, 248, 249, 257, 259]
```

2026-12-02 148 → 2027-01-01 259（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `8a71492bb2c9` · [字段定义](../../DATASET.md)*
