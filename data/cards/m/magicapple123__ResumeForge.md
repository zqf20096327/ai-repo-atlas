# magicapple123/ResumeForge

⭐ 475 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/magicapple123/ResumeForge) · [官网](https://magicapple123.github.io/ResumeForge-official/) · 个人维护 · 中文 README

**本地优先的 AI 简历工作台：求职材料一站式管理与生成**

从职位 JD 解析、匹配分析到简历生成、导出投递、模拟面试与求职统计的端到端流水线。关键机制是事实与措辞分离：Profile 库逐条比对生成内容中的学校/公司/项目名，未确认条目不参与生成，含【待补】标记时阻止导出。本地优先，无账号、数据留在本机；提供只读在线演示，正式使用需本地安装（Windows 安装包/macOS dmg/便携包），首次启动自动准备环境。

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

- Fact ledger 事实账本：仅 confirmed 条目参与生成，防编造
- A4 精确预览直接渲染导出 PDF，排版参数三栏联动
- 支持扫描件 OCR 识别，可选 Auto/仅 OCR/仅视觉三种引擎
- 批量匹配分析：多职位逐一打分排序，后台运行并保存历史

## 适用场景

- 集中管理 JD、简历版本、投递进度与面试复盘
- 生成简历时防止写出从未发生过的经历
- 多个职位同时对比匹配度再决定投递
- 网络表单截图/文件识别后填充个人资料

## 场景标签

`OCR` `文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L14: **A local-first AI resume workbench: no account, no sign-in, and all data stays on your machine.**
> L56: A second problem matters more: **generative models polish wording and also fabricate.** The greatest risk in a resu
> L82: |🧾 Fact ledger|Every claim records the fact, the wording, how strongly you own it and its boundary; **only “confirm

## 星数曲线

```mermaid
xychart-beta
    title "magicapple123/ResumeForge 星数(近 19 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 418 --> 479
    line [423, 428, 433, 435, 439, 442, 445, 452, 457, 459, 462, 465, 466, 467, 468, 471, 472, 473, 474]
```

2026-11-17 423 → 2026-12-16 474（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `60044eaa1a7e` · [字段定义](../../DATASET.md)*
