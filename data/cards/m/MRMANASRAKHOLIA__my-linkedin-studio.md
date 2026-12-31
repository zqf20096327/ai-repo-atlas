# MRMANASRAKHOLIA/my-linkedin-studio

⭐ 20 · TypeScript · 推送 2026-12-30 · [GitHub](https://github.com/MRMANASRAKHOLIA/my-linkedin-studio) · 个人维护

**面向个人 LinkedIn 运营的 AI 内容工作台：调研到发布到分析**

个人 LinkedIn 内容操作系统：从 Google News RSS 拉取实时头条并按内容支柱打分排序，生成选题，AI 写作产出每题 3 份草稿（Gemini 免费层，无 key 时用确定性本地模板），经人工审批后通过 LinkedIn 官方 OAuth 发布，并提供排期日历、失败重试、发布数据与周度 AI 建议。默认审批工作流含 Manual/Assisted/Automatic 三模式与护栏。零配置本地模式用 localStorage 后端运行全部功能；数据持久化需配置 Supabase，许可证为私有。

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

- 每题生成 3 份草稿、覆盖 9 种写法，无 key 时用确定性本地模板
- Google News RSS 实时调研与 profile-fit 打分（0–100）
- LinkedIn 官方 OAuth 服务端发布，令牌加密且不进浏览器
- 零配置本地模式：localStorage 后端支持全部功能

## 适用场景

- 从实时热点选题到 AI 起草再到审批排期的一条龙 LinkedIn 内容运营
- 个人品牌多支柱（技术/金融/商业/领导力）内容规划与数据复盘
- 无 Supabase/无付费 API 的本地零配置试运行

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L10: A personal AI-powered LinkedIn content operating system — research, creation, planning, scheduling, publishing, and
> L106: - Generates 3 distinct drafts per topic across 9 approaches (educational, personal observation, contrarian, indust
> L131: - Default: human approval (Research → AI analysis → Draft → Preview → Approve → Schedule → Publish → Analytics)

## 星数曲线

```mermaid
xychart-beta
    title "MRMANASRAKHOLIA/my-linkedin-studio 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 10 --> 25
    line [11, 14, 19, 21, 22, 24, 22, 20, 20]
```

2026-12-10 11 → 2026-12-31 20（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3284bc0d18e2` · [字段定义](../../DATASET.md)*
