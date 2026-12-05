# magicapple123/ResumeForge

⭐ 467 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/magicapple123/ResumeForge) · [官网](https://magicapple123.github.io/ResumeForge-official/) · 个人维护 · 中文 README

**本地优先的求职工作台：AI 简历编辑+防编造事实台账**

面向求职者的本地优先应用，覆盖从岗位收集、JD 解析、匹配分析、简历生成与排版、多格式导出、投递跟进到模拟面试与复盘的流程。核心机制是事实与措辞分离：Profile 库逐条比对生成内容并触发防编造警告，含【待补】占位时阻断导出。Fact ledger 仅让确认条目参与生成；扫描件可选 OCR 识别引擎。无账号、数据留存本机，Windows/macOS 提供安装包，首启动脚本自动准备环境。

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

- 事实台账：仅'确认'条目参与生成，未确认内容显式规避
- 生成内容逐条比对 Profile 库，触发防编造警告并阻断含【待补】的导出
- JD 粘贴解析、批量匹配分析与 AI 岗位对比（2-12 个岗位排序）
- 扫描件 OCR 引擎可选：Auto/OCR only/Vision only，文本 PDF 走本地 pypdf

## 适用场景

- 把分散的 JD、简历版本、投递进度集中管理并跟踪状态
- 针对具体岗位生成简历并核对事实避免编造经历
- 批量分析多个岗位与个人资料的匹配度
- 准备网申表单信息与模拟面试复盘

## 场景标签

`OCR` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L14: **A local-first AI resume workbench: no account, no sign-in, and all data stays on your machine.**
> L56: A second problem matters more: **generative models polish wording and also fabricate.** The greatest risk in a resu
> L82: |🧾 Fact ledger|Every claim records the fact, the wording, how strongly you own it and its boundary; **only “confirm

## 星数曲线

```mermaid
xychart-beta
    title "magicapple123/ResumeForge 星数(近 23 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 337 --> 478
    line [366, 348, 406, 413, 417, 420, 421, 420, 421, 423, 428, 433, 435, 439, 442, 445, 452, 457, 459, 462, 465, 466, 467]
```

2026-11-02 366 → 2026-12-05 467（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `9149c6924f70` · [字段定义](../../DATASET.md)*
