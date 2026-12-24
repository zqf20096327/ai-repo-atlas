# seacen/meetcap

⭐ 272 · Shell · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/seacen/meetcap) · [官网](https://meetcap.seacen.dev) · 个人维护 · 中文 README

**本地实时转录会议、生成纪元并支持 AI agent 驱动的会议助手**

面向参会者的桌面会议记录应用：录制任意应用、浏览器标签或会议室中的会议，实时生成摘要与术语解释，会后经二次转写修正误听后生成纪要，并导出 Word/PDF；支持中英混说转写、说话人自动区分与术语表学习。所有音频在本机转写不上传；纪要生成可选本机 agent、自有 API key 或内置本地模型。纪要为 Markdown 文件，可存于 iCloud/OneDrive/Obsidian vault。非开源，本仓库承载发行版与 agent skill。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会议全程本机转写，录音不上传，本地模型下文本也不出本机
- 中英混说实时字幕与二遍精转，纪要可导出 Word/PDF
- 说话人自动区分，确认一次后在后续会议中识别同一人
- 支持 Claude Code、Codex 等 20+ agent 驱动录制、检索与纪要

## 适用场景

- 开会走神或遇到陌生话题时靠实时摘要跟上进度
- 保密会议在本机完成转写，纪要用公司自有 AI 或本地模型
- 会后一键导出纪要发给团队
- 事后用 AI 检索历次会议中谁说了什么、定了什么

## 场景标签

`语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L21: Record any meeting you want, free, for as long as you like. If your mind drifts or the topic is new, live summaries
> L28: - **Some meetings can't leave the room.** Your recording is transcribed, speaker by speaker, on your computer and s
> L73: - **From your agent.** Tell your agent "record this one" and it does. Mid-meeting, ask what you missed. Afterward, 

## 星数曲线

```mermaid
xychart-beta
    title "seacen/meetcap 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 269 --> 310
    line [306, 307, 284, 285, 286, 272, 272]
```

2026-11-25 306 → 2026-12-24 272（-34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5bf81b42e618` · [字段定义](../../DATASET.md)*
