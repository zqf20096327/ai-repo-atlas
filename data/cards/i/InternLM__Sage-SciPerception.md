# InternLM/Sage-SciPerception

⭐ 31 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/InternLM/Sage-SciPerception) · [官网](https://internlm.github.io/Sage-SciPerception/) · 组织维护 · 中文 README

**面向科研人员：把晶体/光谱/生信序列等 9 类模态接入语言模型**

通过模块化 projector、统一数据契约与可复现评测，标准化科学表征与语言模型的连接，覆盖光谱、蛋白质、晶体、ECG/EEG、DNA、单细胞等 9 个模态、10 个任务。四个接缝（Encoder/Projector/Backbone/Task）分别规范数据格式、可移植 checkpoint（.safetensors）、向 vLLM completions 注入科学 embedding 的非侵入方式，以及带版本协议与 CPU 确定性打分的评测工具。以 PyPI 包 scipkit 提供，权重发布在 Hugging Face；上游数据集与基础模型遵循各自许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 9 个模态 / 10 个基准任务，每任务提供专用 checkpoint 与评测协议
- Projector 以独立 .safetensors + config.json 发布，可在训练与推理间移植
- 通过 ProjectorSession / prompt_embeds 以非侵入方式注入 vLLM /v1/completions
- EvalKit 提供版本化 holdout 协议、可恢复 run_id 日志与确定性 CPU 打分

## 适用场景

- 用光谱输入预测分子结构或材料形成能
- 对蛋白质界面位点、RNA 家族、剪切位点做分类预测
- 以统一的评测协议复现多模态科学基准分数
- 训练并评估新的科学模态 projector

## 场景标签

`模型评测` `科研工具` `多模态` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L24: Sage-SciPerception standardizes the four orthogonal seams between scientific representations and language models:
> L30: |**3. Backbone**|`ProjectorSession` / `prompt_embeds`|Non-invasive scientific embedding injection for vLLM `/v1/com
> L91: |Benchmark / task|Metric ↑|Score|Checkpoint|Evaluation|

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/Sage-SciPerception 星数(近 8 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-15", "2026-11-18", "2026-11-20", "2026-12-03", "2026-12-04", "2026-12-09"]
    y-axis "stars" 8 --> 33
    line [10, 11, 12, 13, 14, 30, 31, 31]
```

2026-11-10 10 → 2026-12-09 31（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `da68c2ec00ba` · [字段定义](../../DATASET.md)*
