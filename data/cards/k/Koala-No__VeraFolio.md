# Koala-No/VeraFolio

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Koala-No/VeraFolio) · 个人维护 · 中文 README

**本地优先的学习工作台：导入教材，精读、做题与复习**

面向备考人群的本地优先学习工具，资料与学习进度默认存本机（浏览器端用 wa-sqlite，原生端用 SQLite），断网可用。核心流程围绕精读、作答（支持不确定标记）、错题与次日复习计划。AI 功能需用户自行接入模型服务，可拍照求解并预览外发内容；支持 RAG 检索、LangGraph 验算、中英文 OCR、Anki/日历导出。跨设备可经坚果云/Nextcloud/S3 同步。提供 Web、Windows、Linux、Android 安装包，另有 11408 考研学科包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先：资料与进度存本机，断网可继续学习
- 支持 PDF/DOCX/PPTX 等多格式导入与中英文 OCR
- 闪卡导出 Anki .apkg/TSV，复习计划导出 .ics 日历
- 跨设备同步支持坚果云、Nextcloud、S3 兼容存储

## 适用场景

- 导入考研教材，按章节做题并跟踪错题复习
- 手写批注讲义，做不确定标记供次日复习
- 自托管同步中心，在电脑与手机间继续学习
- 导出 Anki 闪卡进行间隔记忆训练

## 场景标签

`RAG` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L37: Web 在浏览器里用 wa-sqlite 保存资料，原生端用 SQLite。学习进度由 LearningLedger 回放事件生成。需要跨端同步或服务端验算时，可接入 FastAPI 与 PostgreSQL。
> L120: 资料和学习进度默认存在本机，断网也能接着做昨天的题。想让 AI 看看某一步推导，可以接入自己的模型，把那一步拍下来，和问题一起发给它。
> L63: 装好就能读讲义、做题和复习，不用注册账号，也不用配模型。已有学习记录可以先看升级指南。

## 星数曲线

```mermaid
xychart-beta
    title "Koala-No/VeraFolio 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7a804fca4c02` · [字段定义](../../DATASET.md)*
