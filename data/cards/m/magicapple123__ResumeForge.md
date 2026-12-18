# magicapple123/ResumeForge

⭐ 476 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/magicapple123/ResumeForge) · [官网](https://magicapple123.github.io/ResumeForge-official/) · 个人维护 · 中文 README

**本地优先的 AI 简历工作台：求职材料一站式管理与防编造生成**

面向求职者的本地应用，覆盖从职位筛选到面试复盘的流程：JD 解析、匹配分析、简历生成与 A4 精确排版预览、多格式导出、投递追踪、模拟面试与求职分析。关键机制是事实与措辞分离——Fact Ledger 记录每条事实声明，生成内容逐条比对 Profile 库并在不匹配时给出防编造警告，含未填标记时阻断导出。支持 Windows/macOS 安装包或源码运行，无需账号，数据留在本机；OCR 与模型调用按用户配置的 key 计费。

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

- Fact Ledger 事实台账：仅"已确认"条目参与生成，未填标记阻断导出
- 本地优先：无账号无登录，数据留在本机，照片不发送给模型
- JD 解析、逐行匹配分析（5 种结论类型）与批量/后台分析
- 无文本层扫描件的 OCR 识别，可选 Auto/仅 OCR/仅视觉三种引擎

## 适用场景

- 集中管理 JD、简历版本与投递进度，替代碎片化记录
- 生成简历时防止模型编造经历
- 对多个职位批量做匹配度分析并排序
- 填写网申表单时自动识别字段并人工校对

## 场景标签

`OCR` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L14: **A local-first AI resume workbench: no account, no sign-in, and all data stays on your machine.**
> L56: A second problem matters more: **generative models polish wording and also fabricate.** The greatest risk in a resu
> L82: |🧾 Fact ledger|Every claim records the fact, the wording, how strongly you own it and its boundary; **only “confirm

## 星数曲线

```mermaid
xychart-beta
    title "magicapple123/ResumeForge 星数(近 20 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 424 --> 480
    line [428, 433, 435, 439, 442, 445, 452, 457, 459, 462, 465, 466, 467, 468, 471, 472, 473, 474, 475, 476]
```

2026-11-19 428 → 2026-12-18 476（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `49075ed7a802` · [字段定义](../../DATASET.md)*
