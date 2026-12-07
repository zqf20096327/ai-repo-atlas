# magicapple123/ResumeForge

⭐ 468 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/magicapple123/ResumeForge) · [官网](https://magicapple123.github.io/ResumeForge-official/) · 个人维护 · 中文 README

**本地优先的 AI 简历工作台：求职全流程管理+防编造生成**

面向求职者的本地优先桌面应用，覆盖从 JD 解析、匹配分析、简历生成、多格式导出到投递跟踪、模拟面试与求职数据分析的全流程。关键机制是事实与措辞分离：Profile 库中逐条比对生成内容的机构与项目名称，未确认条目不参与生成，含【待补】标记时阻止导出。无账号、数据留在本机；提供 Windows 安装包、macOS dmg、便携包及只读在线演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事实台账：仅确认条目参与生成，含待补标记阻断导出
- JD 逐行匹配分析（五种判定、不带百分比），支持批量后台分析
- 扫描件 OCR 识别可选 DeepSeek 引擎，文本 PDF 走本地 pypdf 路径
- A4 精确模式预览与细粒度排版/分页控制，多格式导出

## 适用场景

- 针对不同职位 JD 定向生成并管理多版本简历
- 追踪投递进度、整理面试题与复盘
- 生成简历时校验内容是否忠于个人真实经历

## 场景标签

`AI 写作` `OCR` · 领域:内容生成

## 证据(README 行号)

> L14: **A local-first AI resume workbench: no account, no sign-in, and all data stays on your machine.**
> L56: A second problem matters more: **generative models polish wording and also fabricate.** The greatest risk in a resu
> L82: |🧾 Fact ledger|Every claim records the fact, the wording, how strongly you own it and its boundary; **only “confirm

## 星数曲线

```mermaid
xychart-beta
    title "magicapple123/ResumeForge 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 336 --> 480
    line [348, 406, 413, 417, 420, 421, 420, 421, 423, 428, 433, 435, 439, 442, 445, 452, 457, 459, 462, 465, 466, 467, 468, 468]
```

2026-11-07 348 → 2026-12-07 468（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5fc622c125dd` · [字段定义](../../DATASET.md)*
