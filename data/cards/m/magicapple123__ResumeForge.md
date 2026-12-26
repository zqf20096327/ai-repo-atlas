# magicapple123/ResumeForge

⭐ 478 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/magicapple123/ResumeForge) · [官网](https://magicapple123.github.io/ResumeForge-official/) · 个人维护 · 中文 README

**本地优先的 AI 简历工作台：求职全流程与防编造事实台账**

一款本地优先的简历与求职管理工作台：从职位解析、匹配分析、简历生成、多格式导出，到投递跟踪、模拟面试与求职统计，形成端到端流程。关键机制是事实与措辞分离的事实台账：生成内容中的学校、公司、项目名逐条与 Profile 库比对，不符触发防编造警告，含未填【待补】标记的导出会被阻止并标注位置。无账号、数据留在本机；提供 Windows 安装包、macOS dmg、便携包及源码启动方式，另有只读在线演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事实台账仅允许'confirmed'条目参与生成，未确认内容被明确规避
- 含【待补】标记的简历导出被阻止并给出精确位置
- JD 解析、逐条匹配分析（5 类判定、无百分比）、批量 AI 职位对比与排序
- 扫描件 OCR 三种引擎模式可选（Auto/仅 OCR/仅视觉），文本 PDF 走本地 pypdf 不出机器

## 适用场景

- 集中管理 JD、简历版本、投递进度与面试复盘，替代零散的笔记和文件夹
- 生成简历时校验内容是否与真实经历一致，防止编造
- 对多个职位批量做匹配分析与排序，辅助投递决策
- 填写网申表单时用文本识别自动映射已有字段

## 场景标签

`OCR` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L14: **A local-first AI resume workbench: no account, no sign-in, and all data stays on your machine.**
> L56: A second problem matters more: **generative models polish wording and also fabricate.** The greatest risk in a resu
> L82: |🧾 Fact ledger|Every claim records the fact, the wording, how strongly you own it and its boundary; **only “confirm

## 星数曲线

```mermaid
xychart-beta
    title "magicapple123/ResumeForge 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 450 --> 480
    line [452, 457, 459, 462, 465, 466, 467, 468, 471, 472, 473, 474, 475, 476, 475, 476, 477, 478, 478]
```

2026-11-27 452 → 2026-12-26 478（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `130580ab88de` · [字段定义](../../DATASET.md)*
