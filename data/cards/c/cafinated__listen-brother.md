# cafinated/listen-brother

⭐ 3 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/cafinated/listen-brother) · [官网](https://cafinated.github.io/listen-brother/) · 个人维护

**Mac 应用：把你给的资料转成可听的课程或朗读**

开源 macOS 应用，接受链接、YouTube 视频、PDF、照片、Word、PowerPoint、EPUB 或文本，提供三种输出：Teach me（逐步讲解配图片、测验与笔记）、Summarize（要点朗读）、Read aloud（全文朗读）。架构上把任务分工：朗读、OCR、网页清理在本机完成，讲解/摘要/问答由用户自选的云端计划（Claude/ChatGPT）或本地模型（Ollama、LM Studio、OpenAI 格式端点）完成；本地路径不消耗 AI 额度。约 2,000 行 Swift 与 HTML/JS，MIT 许可，需自行放行 Gatekeeper。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Teach me / Summarize / Read aloud 三种内容消费模式
- 语音、OCR、网页清理均可自选组件，含本地模型选项
- 本地模型路径不消耗 AI 额度，数据留在 Mac 上
- 句子级高亮、画中画小窗、导出音频文件

## 适用场景

- 把论文或长文转成通勤时可听的讲解课程
- 无障碍场景下用朗读替代阅读屏幕内容
- 用本地模型离线生成摘要，数据不出本机

## 场景标签

`语音合成` `OCR` `文档问答` · 领域:内容生成

## 证据(README 行号)

> L6: A free, open source Mac app that reads anything to you, or teaches it to you.
> L37: |**Teach, summarize and answer** on your Mac|A model on your Mac through Ollama, LM Studio or anything that speaks 

## 星数曲线

```mermaid
xychart-beta
    title "cafinated/listen-brother 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c252a2ab7b02` · [字段定义](../../DATASET.md)*
