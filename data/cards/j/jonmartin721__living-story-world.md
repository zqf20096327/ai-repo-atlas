# jonmartin721/living-story-world

⭐ 13 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/jonmartin721/living-story-world) · 个人维护

**用本地 AI 模型写故事并生成插图的个人互动小说应用**

在本地运行的开源应用：逐章生成插图书故事，用户在每章末尾的三个选项中决定走向，或自行改写；角色配有肖像，后续插图据其生成以保持面孔一致。上下文机制拼接近期章节全文、旧章摘要与角色位置，并按模型读取长度裁剪。支持 EPUB/网页导出、12 种插画风格与 12 种故事类型、语音朗读、库与 Ctrl+K 全文检索。需自行运行模型服务器（24GB 显存可跑推荐写作模型），插图需 ComfyUI（约 13GB 显存），朗读用 Kokoro。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 角色肖像驱动的插画一致性机制
- 章节记忆：近期全文+旧章摘要+角色位置拼接进上下文
- 本地优先：写作/插图/朗读均可不联网完成，托管服务仅可选
- 支持 OpenAI 兼容服务器与自定义 ComfyUI 工作流

## 适用场景

- 在自己电脑上写有插图的互动故事
- 让角色和剧情在多章节间保持连续
- 导出 EPUB 或网页版图故事书

## 场景标签

`AI 写作` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L19: Living Storyworld writes an illustrated story one chapter at a time. You decide what happens next, the app remember
> L84: |**Writing**|Ollama, LM Studio, llama.cpp, vLLM, KoboldCpp or any other OpenAI-compatible server|OpenAI, Gemini, Op
> L85: |**Illustrations**|ComfyUI, with FLUX.2 klein built in or your own workflow|AI Horde, OpenAI|

## 星数曲线

```mermaid
xychart-beta
    title "jonmartin721/living-story-world 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `764bf5563aaf` · [字段定义](../../DATASET.md)*
