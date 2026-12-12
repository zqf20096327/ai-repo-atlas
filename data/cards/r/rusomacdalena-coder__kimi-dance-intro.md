# rusomacdalena-coder/kimi-dance-intro

⭐ 10 · JavaScript · 推送 2026-12-02 · [GitHub](https://github.com/rusomacdalena-coder/kimi-dance-intro) · [官网](https://kimidance.com) · 个人维护 · 中文 README

**给影视从业者做 AI 拉片：视频自动转剧本、节奏分析与分镜表**

积米律动是一款 AI 拉片工具：输入 mp4/mov/mkv/avi 视频（≤2GB），流水线经 Whisper 语音转录、PySceneDetect 切镜、多模态大模型标注、LLM 成稿，输出行业模板格式的文学剧本、叙事节奏分析（钩子/冲突点/高潮/情绪曲线）和逐镜头分镜速查表 CSV。红线机制是台词按原音保留、不经 AI 改写。产品形态为 macOS 桌面应用，本地运行、视频不离开用户电脑，当前内测发放中。本仓库仅包含官网（Astro）源码与介绍文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 视频自动生成文学剧本、叙事节奏分析与分镜速查表（CSV）
- 台词按原音保留、不经 AI 改写
- macOS 桌面应用本地运行，视频不上传
- 案例库输出 agent 友好的 Markdown 镜像

## 适用场景

- 短剧/长视频投稿前生成拉片分析材料
- 按镜头整理景别、运镜、台词与情绪的速查表
- 做剧本结构与叙事节奏的拆解学习

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: > 积米律动（Kimidance）是一款 AI 拉片工具：输入一部短剧或长视频，自动输出文学剧本、叙事节奏分析和分镜速查表；台词不经 AI 改写。
> L31: **Pipeline**：Python 3.12 + Whisper ASR + PySceneDetect + 多模态大模型标注 + LLM 成稿
> L41: 本仓库包含 kimidance.com 官网源码（Astro）与公开介绍文档。

## 星数曲线

```mermaid
xychart-beta
    title "rusomacdalena-coder/kimi-dance-intro 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9df8660af586` · [字段定义](../../DATASET.md)*
