# LDJ-creat/video-helper

⭐ 54 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/LDJ-creat/video-helper) · [官网](https://ldj-creat.github.io/video-helper-landing/) · 个人维护 · 中文 README

**AI 视频学习助手：自动生成思维导图、笔记与总结**

面向学习者的视频分析工具：输入 B站/YouTube/TikTok 链接或上传本地 MP4/MKV，自动完成下载、音频转录、内容提取与结构化分析，生成可交互的思维导图与要点总结，节点与视频时间戳双向跳转。内置多轮 AI 问答与基于知识点的测验生成。转录默认本地 faster-whisper，可配置 DashScope/OpenAI/火山引擎云 ASR 加速；长视频用 MapReduce 策略并行分析。提供桌面安装包、Docker 部署与源码构建三种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 思维导图节点与视频时间戳双向跳转定位
- 云 ASR（DashScope/OpenAI/火山引擎）优先，本地 faster-whisper 兜底
- 长视频 MapReduce 策略：多 LLM 并行分析后由主 LLM 汇总
- 可作为 Claude Code/Antigravity/GitHub Copilot 等 AI 编辑器的 skill 使用

## 适用场景

- 把课程或播客视频转成思维导图和结构化笔记
- 边看视频边向 AI 提问理解难点
- 根据视频知识点自动生成练习题巩固复习
- 为本地视频建立可跳转的内容索引

## 场景标签

`知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: **Video Helper** is an AI-powered **Video Learning Assistant** and **Study Tool** designed to significantly improve
> L18: This project adopts a full-stack Monorepo architecture and integrates advanced **LLM analysis pipelines**. Users si
> L58:  - **AI Pipeline**: LLM (analysis/summarization); transcription via optional cloud ASR or local faster-whisper

## 星数曲线

```mermaid
xychart-beta
    title "LDJ-creat/video-helper 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-15", "2026-11-19", "2026-11-25", "2026-11-26", "2026-12-07"]
    y-axis "stars" 50 --> 55
    line [51, 52, 53, 54, 53, 54, 54]
```

2026-11-07 51 → 2026-12-07 54（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `c7242948d662` · [字段定义](../../DATASET.md)*
