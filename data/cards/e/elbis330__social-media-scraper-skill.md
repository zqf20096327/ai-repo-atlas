# elbis330/social-media-scraper-skill

⭐ 11 · Shell · MIT · 推送 2026-06-06 · [GitHub](https://github.com/elbis330/social-media-scraper-skill) · 个人维护

**给 AI agent 的社交媒体帖抓取技能：链接转结构化数据**

以 SKILL.md + 安装脚本形式分发的 Agent Skill，装入支持该格式的 agentic AI 编码助手后，用户只需提供社交媒体链接，agent 自动调用 yt-dlp、instaloader、bird、faster-whisper、google-genai 等工具，产出元数据、评论、语音转录与 Gemini Vision 画面分析。支持 Instagram、TikTok、Twitter/X、YouTube 四个平台，工具失败时按 bird → Jina → 浏览器顺序回退。仅支持公开内容；无 Gemini API key 时仍可用但缺少画面分析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单链接产出四层信息：元数据、评论、faster-whisper 转录、Gemini Vision 画面分析
- 自动检测平台，多工具回退链（bird → Jina → browser）
- 交互式 setup.sh 与免询问 install.sh 两种脚本安装
- 转录自动检测 99 种语言

## 适用场景

- 让 AI agent 汇总一条 Instagram reel 或 YouTube 长视频的内容
- 记者核实与存档即将删除的公开帖子
- 为数据集构建批量抽取公开社媒帖子数据
- 监测品牌提及与竞品内容动态

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: > **Drop a single link, and your AI agent fetches everything.** Instagram reel, TikTok video, Twitter thread, YouTub
> L5: A portable, tool-agnostic **Agent Skill**: a single `SKILL.md` plus install scripts that work with any agentic AI co
> L31: 3. 🎙️ Speech transcription (faster-whisper)

## 星数曲线

```mermaid
xychart-beta
    title "elbis330/social-media-scraper-skill 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-28", "2026-12-30"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-14 10 → 2026-12-30 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `f05c71123c01` · [字段定义](../../DATASET.md)*
