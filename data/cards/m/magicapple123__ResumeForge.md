# magicapple123/ResumeForge

⭐ 459 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/magicapple123/ResumeForge) · [官网](https://magicapple123.github.io/ResumeForge-official/) · 个人维护 · 中文 README

**本地优先的求职简历工作台：AI 生成简历并防止编造**

覆盖从 JD 筛选到面试复盘全流程的本地应用：职位解析与批量管理、逐行匹配分析、简历生成与 A4 精确排版预览、多格式导出、申请追踪、模拟面试与求职统计。关键机制是事实与措辞分离：事实台账只允许「已确认」条目参与生成，生成内容逐条与 Profile 库比对，不符触发防编造警告，含【待补】标记则阻止导出。无账号，数据留在本机；AI 生成需在设置中配置模型密钥。Windows/macOS 提供安装包或便携包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事实台账机制：仅「已确认」事实参与生成，防编造警告与待补标记阻断导出
- 13 个板块 Profile 库与 Plan 机制，按板块/字段控制哪些材料可被生成或打印
- 扫描件 OCR 三种引擎模式（Auto/仅 OCR/仅 Vision），文本 PDF 走本地 pypdf 不出本机
- 批量匹配分析、职位对比、JD 结构化拆解等后台 AI 任务

## 适用场景

- 本地管理多个职位申请进度与简历版本
- 为不同职位生成匹配的简历并防止内容编造
- 截图识别网页表格字段自动填写申请表
- 求职全程从 JD 解析到面试复盘一站式记录

## 场景标签

`OCR` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L14: **A local-first AI resume workbench: no account, no sign-in, and all data stays on your machine.**
> L56: A second problem matters more: **generative models polish wording and also fabricate.** The greatest risk in a resu
> L82: |🧾 Fact ledger|Every claim records the fact, the wording, how strongly you own it and its boundary; **only “confirm

## 星数曲线

```mermaid
xychart-beta
    title "magicapple123/ResumeForge 星数(近 25 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 337 --> 470
    line [356, 357, 362, 364, 365, 366, 348, 406, 413, 417, 420, 421, 420, 421, 423, 428, 433, 435, 439, 442, 445, 452, 457, 459, 459]
```

2026-10-28 356 → 2026-11-30 459（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ecbcc55fe875` · [字段定义](../../DATASET.md)*
