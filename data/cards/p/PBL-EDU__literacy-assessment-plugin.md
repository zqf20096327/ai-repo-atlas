# PBL-EDU/literacy-assessment-plugin

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/PBL-EDU/literacy-assessment-plugin) · 组织维护 · 中文 README

**教师用 Obsidian 插件：项目式学习素材 AI 整理与报告生成**

本地优先的 Obsidian 插件，面向项目式学习教学场景。按「项目/课程 → 行动/课时 → 步骤」组织教学数据，教师将照片、学案、录音等素材存入本地库后，调用自行配置的 DeepSeek API 完成短音频转写、OCR、图像说明与记录整理，进而生成面向家长的行动过程记录及内部使用的项目报告、学生成长报告与学期报告。支持基于素养框架设定目标；行动过程记录需在家长同意与组织管理员审核后才可公开，公开版使用别名与策展快照。仅支持桌面端（依赖 Node/Electron 做本地媒体处理），需 Obsidian 1.13.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 整理覆盖短音频转写、OCR、图像描述与笔记整理，单一 DeepSeek API key 即可
- 本地优先：数据文件夹为唯一事实来源，不采集遥测、不上传整个库
- 生成家长版行动过程记录与内部项目/学生/学期报告，行动层不评分
- 公开发布需监护人同意与组织管理员审核，采用别名与策展快照

## 适用场景

- 收集课堂素材并自动转写、整理为行动过程记录
- 生成学生成长报告与学期报告
- 在组织部署下提交经审核的公开版记录

## 场景标签

`知识库管理` `语音识别` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L3: A local-first Obsidian plugin for literacy teaching, action records, and growth reports in project-based learning.
> L14: - Scan materials and run AI organization: short-audio transcription, OCR, image descriptions, and notes.
> L81: 4. Add a DeepSeek API key for AI features; optionally add GetNote API Key and Client ID for recorder sync.

## 星数曲线

```mermaid
xychart-beta
    title "PBL-EDU/literacy-assessment-plugin 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `76c0a9f5bcd6` · [字段定义](../../DATASET.md)*
