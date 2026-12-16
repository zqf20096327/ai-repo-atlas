# Maimuzamilhu/toondirector

⭐ 7 · Python · MIT · 推送 2026-11-04 · [GitHub](https://github.com/Maimuzamilhu/toondirector) · 个人维护

**在普通 PC 上把一个主题生成完整 2D 动画视频的开源 Windows 应用**

ToonDirector 是 Windows 桌面应用（PySide6/Qt），流程覆盖选题检索（Wikipedia 与可选 Tavily）、脚本撰写、角色与场景绘制、11 种语言配音或用户自录声音转换、逐帧动作演出，到合成音乐、音效与逐词字幕，输出 30 秒至 60 分钟的宽屏或 Shorts 视频；也可把用户已有视频重绘为 2D 卡通并保留原声。LLM 作为创作大脑，可接入 16 个提供方并按优先级自动切换，无需显卡，普通笔记本即可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主题→脚本→绘制→演出→剪辑的全流程自动生成，每步结果可断点续作
- 16 个 AI 提供方可配置排序，额度用尽自动切换下一个
- 无需显卡，实机演示在无 GPU 的 i5/8GB 笔记本上运行
- 本地绘制、语音转换与导出，配音支持 11 种语言

## 适用场景

- 输入一个话题自动生成带解说的 2D 动画科普视频
- 把自己的视频转成保留原声的 2D 卡通
- 在无显卡的普通笔记本上离线绘制和导出动画

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L21: ToonDirector researches your topic, writes the script, draws the places and characters, records the narration, acts
> L102: |Groq, Google Gemini, OpenRouter, Cerebras, Mistral, SambaNova, NVIDIA NIM, Cohere|DeepSeek, OpenAI, Anthropic Cla

## 星数曲线

```mermaid
xychart-beta
    title "Maimuzamilhu/toondirector 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-06", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 6, 7, 7]
```

2026-11-27 3 → 2026-12-16 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-27 · 置信度 high · 依据 README sha `da3462f45d67` · [字段定义](../../DATASET.md)*
