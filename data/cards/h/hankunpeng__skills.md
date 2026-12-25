# hankunpeng/skills

⭐ 26 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/hankunpeng/skills) · 个人维护 · 中文 README

**面向 AI agent 的日常工作技能合集（16 个，npx 安装）**

为 Google Antigravity 与开放 agent skills 生态编写的技能集合，共 16 个技能，通过 `npx skills add` 按名或全量安装。覆盖范围包括：Git 提交规范化与语义化版本建议（cc、svr）、GFM/Obsidian Markdown 写作（gfm、ofm）、教学式讲解与苏格拉底式辅导（eli5、tutor）、YouTube 字幕下载并用 Gemini 模型总结、LlamaParse API 解析 PDF/docx/pptx/xlsx、网页抓取转 Markdown（clip）、中文排版 lint、X(Twitter) 发帖、系统 Chrome 复用配置、Codex 会话清理等。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个技能，按名/多选/全量/全局四种方式安装
- clip 技能基于 Chrome CDP 抓取网页，多层去广告并转 GFM/OFM
- yt-summarize 下载 YouTube 字幕并用 Gemini 模型总结
- cc 技能执行 Conventional Commits 校验与带校验附件的 scoped Git 提交

## 适用场景

- 让 agent 按规范管理提交与推荐语义化版本号
- 抓取网页或视频字幕并整理成 Markdown 笔记
- 解析复杂 PDF/Office 文档为 Markdown 或结构化 JSON
- 用 eli5/tutor 技能辅助学习与讲解复杂主题

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: A collection of custom AI agent skills for improving daily work efficiency.
> L7: ## Available Skills
> L9: This repository contains the following skills:

## 星数曲线

```mermaid
xychart-beta
    title "hankunpeng/skills 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-17", "2026-12-18", "2026-12-25"]
    y-axis "stars" 25 --> 28
    line [26, 27, 26, 26]
```

2026-11-26 26 → 2026-12-25 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `37ad57bc8ecb` · [字段定义](../../DATASET.md)*
