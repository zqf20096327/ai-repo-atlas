# MRMANASRAKHOLIA/my-linkedin-studio

⭐ 24 · TypeScript · 推送 2026-12-19 · [GitHub](https://github.com/MRMANASRAKHOLIA/my-linkedin-studio) · 个人维护

**面向个人 LinkedIn 运营的 AI 内容工作台：调研、撰写、排期、发布与分析**

基于 Next.js 16 + Supabase + Vercel 的个人 LinkedIn 内容管理系统，覆盖选题调研、草稿生成、日历排期、发布与分析全流程。AI 部分通过 provider 抽象接入 Google Gemini 免费层生成草稿与推荐，未配置密钥时回退到确定性本地模板并明确标注。支持 Google News RSS 实时选题、LinkedIn 官方 OAuth 发布与人工回退，默认人工审批，自动模式带频率与话题护栏。提供零配置本地模式（localStorage 后端），仓库标注为私有许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 草稿生成走 provider 抽象，默认 Gemini 免费层，无密钥时回退本地模板并明确标注
- Google News RSS 实时选题，按内容支柱评分排序，无需 API key
- 审批工作流三模式（手动/辅助/自动），自动模式带话题排除、每周上限、事实核查等护栏
- 零配置本地模式：无 Supabase 时以 localStorage 持久化全部功能

## 适用场景

- 为个人 LinkedIn 账号做选题调研并批量生成草稿
- 按内容日历排期发布并追踪互动数据
- 不配置外部服务即可在本地试用完整流程

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L3: A personal AI-powered LinkedIn content operating system — research, creation, planning, scheduling, publishing, and 
> L12: - **AI:** Provider abstraction (Google Gemini free tier by default, local templates without a key)
> L99: - Generates 3 distinct drafts per topic across 9 approaches (educational, personal observation, contrarian, industr

## 星数曲线

```mermaid
xychart-beta
    title "MRMANASRAKHOLIA/my-linkedin-studio 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 10 --> 25
    line [11, 14, 19, 21, 22, 24, 24]
```

2026-12-10 11 → 2026-12-19 24（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `d06e7e853f0f` · [字段定义](../../DATASET.md)*
