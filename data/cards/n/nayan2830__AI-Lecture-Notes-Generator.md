# nayan2830/AI-Lecture-Notes-Generator

⭐ 3 · CSS · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/nayan2830/AI-Lecture-Notes-Generator) · 个人维护

**把课程录像转成转录、笔记与题目的 Flask 学习工具**

基于 Flask 的本地 Web 应用：上传课程视频后，本地运行 Whisper Base 做语音转录，通过 OpenRouter API 生成摘要、标题、结构化笔记、速查表、面试问答、选择题与主题标签，并用 BERTScore（RoBERTa-large）评估转录与摘要的语义相似度。生成内容存入 SQLite，支持按标题/标签检索。限制：客户端仅接受以 :free 结尾的模型 ID，开发验证仅在 Windows CPU 环境完成，长转录按 20 万字符分块处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Whisper Base 转录 + OpenRouter 生成摘要/笔记/MCQ 等六类学习材料
- BERTScore 评估转录与摘要语义相似度
- 独立修复工具可恢复未完成记录并复用已存转录
- CSRF 防护、HTML 消毒与上传大小/标题限制

## 适用场景

- 把课程录像整理成笔记和复习材料
- 为录播内容自动生成面试题与选择题
- 按标题或主题标签检索已有讲座库

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: A Flask-based application that converts lecture videos into structured learning materials using local speech recogni
> L5: Upload a lecture recording to generate a transcript, descriptive title, summary, detailed notes, cheatsheet, intervi
> L260: The external generation endpoint is `POST https://openrouter.ai/api/v1/chat/completions`. Both the main applicatio

## 星数曲线

```mermaid
xychart-beta
    title "nayan2830/AI-Lecture-Notes-Generator 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0c2fb4167b9c` · [字段定义](../../DATASET.md)*
