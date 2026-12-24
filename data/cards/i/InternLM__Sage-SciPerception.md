# InternLM/Sage-SciPerception

⭐ 32 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/InternLM/Sage-SciPerception) · [官网](https://internlm.github.io/Sage-SciPerception/) · 组织维护 · 中文 README

**把晶体/光谱/生物序列接入语言模型的科学感知工具库**

以模块化 projector 为核心，标准化科学表征与语言模型之间的四个接缝：encoder 数据契约、projector checkpoint（.safetensors）、backbone 注入接口（ProjectorSession/prompt_embeds）与评测验证（EvalKit）。以 scipkit 包发布，含 scip CLI 用于环境检查、权重下载与评测打分。覆盖 21 种模态（19 学科）、37 个基准、17 个 checkpoint，权重托管于 Hugging Face。支持 CPU 评分，推理搭配 vLLM，训练经 XTuner SFT。上游数据集与基础模型许可各归其主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四接口标准化：encoder/projector/backbone/task-verifier
- scip CLI：环境检查、权重下载、评测与 scorecard
- 覆盖 21 种科学模态、37 个基准、17 个 checkpoint
- 非侵入式科学嵌入注入 vLLM /v1/completions 与 XTuner SFT

## 适用场景

- 让语言模型读取晶体、光谱、RNA/蛋白序列并输出预测
- 训练与评测面向科学数据的模态 projector
- 复现基准结果并提交可复现评测分数

## 场景标签

`模型评测` `多模态` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L3:  Standardize how crystals, spectra, biological sequences, and biosignals connect to language models through modular 
> L30: |**3. Backbone**|`ProjectorSession` / `prompt_embeds`|Non-invasive scientific embedding injection for vLLM `/v1/com

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/Sage-SciPerception 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-04", "2026-12-15", "2026-12-24"]
    y-axis "stars" 13 --> 33
    line [14, 30, 31, 32, 32]
```

2026-11-25 14 → 2026-12-24 32（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `fea8edeaab53` · [字段定义](../../DATASET.md)*
