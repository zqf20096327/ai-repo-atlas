# InternLM/Sage-SciPerception

⭐ 33 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/InternLM/Sage-SciPerception) · [官网](https://internlm.github.io/Sage-SciPerception/) · 组织维护 · 中文 README

**连接科学数据与语言模型的科学感知投影器工具包**

标准化晶体、光谱、生物序列与生物信号四类科学表征接入语言模型的流程：通过模块化投影器（encoder/projector/backbone/task 四个接缝）、统一数据契约与可复现评测协议，将科学嵌入注入 vLLM 推理或 XTuner 训练。提供 scipkit Python 包与 scip CLI，覆盖 33 种模态、50 个基准、31 个已发布检查点，权重托管于 Hugging Face，Apache 2.0 许可，需 Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 33 种科学表征模态与 50 个基准，发布 31 个检查点
- 统一的 `sage-projector-v1` 检查点格式（.safetensors + config.json）可在训练与服务间移植
- 通过 `ProjectorSession`/`prompt_embeds` 向 vLLM `/v1/completions` 非侵入式注入科学嵌入
- 提供 scip CLI：环境检查（scip doctor）、检查点下载、确定性 CPU 评分

## 适用场景

- 将晶体、光谱、ECG 等科学数据接入语言模型做预测
- 在 vLLM 服务中为科学任务注入嵌入
- 按版本化协议复现科学基准评测

## 场景标签

`模型评测` `多模态` · 领域:评测与运维

## 证据(README 行号)

> L26: Sage-SciPerception standardizes the four orthogonal seams between scientific representations and language models:
> L32: |**3. Backbone**|`ProjectorSession` / `prompt_embeds`|Non-invasive scientific embedding injection for vLLM `/v1/com

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/Sage-SciPerception 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-15", "2026-12-25", "2026-12-26"]
    y-axis "stars" 13 --> 34
    line [14, 30, 31, 32, 33, 33]
```

2026-11-27 14 → 2026-12-26 33（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8525ee61aaee` · [字段定义](../../DATASET.md)*
