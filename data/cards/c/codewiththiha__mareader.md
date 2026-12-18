# codewiththiha/mareader

⭐ 169 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/codewiththiha/mareader) · 个人维护

**跨平台 PDF/EPUB 阅读器，支持并排阅读、笔记、离线朗读与 AI 释义**

基于 Rust/egui 的桌面 PDF 与 EPUB 阅读器，支持最多四窗格并排阅读、竖排中文 EPUB、笔记与高亮面板。朗读功能可离线运行，提供 Kokoro、Piper、Kitten、Phonon 四种本地语音引擎的模型目录与下载。AI 部分按任务选择 provider 与模型，支持托管服务与 OpenAI 兼容本地服务，提供词语释义、总结、翻译、简化等阅读工具；CEFR 词级标注配合词典或 AI 查词。官方提供三平台安装包，macOS 未签名需手动解除隔离，也可用 cargo 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四窗格并排阅读与竖排中文 EPUB 显示
- 四种本地语音引擎（Kokoro/Piper/Kitten/Phonon）离线朗读
- AI 阅读工具支持托管与 OpenAI 兼容本地服务
- CEFR 词级阴影标注与上下文查词

## 适用场景

- 并排对照阅读多本书或参考文献
- 离线听书朗读英文或中文电子书
- 阅读外语材料时按词汇水平做查词与 AI 释义

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L5:  A reader for PDFs and EPUBs, shaped around the way you read.
> L22: |AI reading tools|Explain words in context, summarize, translate, simplify, and organize a library.|AI guide|
> L24: |AI model setup|Choose providers and models by task, including hosted and OpenAI-compatible local services.|Model s

## 星数曲线

```mermaid
xychart-beta
    title "codewiththiha/mareader 星数(近 15 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 30 --> 177
    line [42, 120, 138, 143, 145, 147, 150, 154, 156, 157, 159, 161, 164, 165, 165]
```

2026-11-23 42 → 2026-12-18 165（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `267f59215f20` · [字段定义](../../DATASET.md)*
