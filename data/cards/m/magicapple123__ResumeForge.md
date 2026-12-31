# magicapple123/ResumeForge

⭐ 493 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/magicapple123/ResumeForge) · [官网](https://magicapple123.github.io/ResumeForge-official/) · 个人维护 · 中文 README

**本地运行的 AI 求职工作台：简历编辑与防编造追溯**

本地优先的简历与求职管理工作台，覆盖从职位解析、匹配分析、简历生成、导出投递到面试复盘的流程。核心机制是将「事实」与「措辞」分离：生成内容逐条与 Profile 库比对，不符即触发防编造警告，含未填写【待补】标记时阻止导出。无账号，数据留在本机；Windows/macOS 提供安装包，首启脚本自动准备环境。AI 功能依赖用户配置的模型 key，扫描件 OCR 需 DeepSeek key。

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

- 事实台账机制：仅「已确认」条目参与生成，未确认项被明确避开
- 防编造警告：生成内容与 Profile 库逐条比对，不匹配即提示
- A4 精确预览渲染导出 PDF 本身，参数改动三栏同步更新
- 89 项功能：职位管理、批量匹配分析、模拟面试、投递追踪等

## 适用场景

- 集中管理职位、简历版本与投递进度，解决求职材料碎片化
- 生成简历时拦截虚构经历，确保内容可追溯
- 批量分析多个职位的匹配度并排序比较
- 填写网申表单时从截图/PDF 识别字段并人工校对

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
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 459 --> 496
    line [462, 465, 466, 467, 468, 471, 472, 473, 474, 475, 476, 475, 476, 477, 478, 477, 479, 485, 493]
```

2026-12-02 462 → 2026-12-31 493（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `e41e5b62bb5b` · [字段定义](../../DATASET.md)*
