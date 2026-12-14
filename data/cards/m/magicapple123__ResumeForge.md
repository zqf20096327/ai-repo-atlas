# magicapple123/ResumeForge

⭐ 473 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/magicapple123/ResumeForge) · [官网](https://magicapple123.github.io/ResumeForge-official/) · 个人维护 · 中文 README

**给求职者的本地简历编辑与投递全流程工作台**

本地优先的简历工作台，数据留在本机、无需账号登录。核心是一条从 JD 解析、匹配分析、简历生成到导出投递、面试复盘的流水线。关键机制是事实与措辞分离：Fact ledger 只允许'已确认'条目参与生成，生成结果与 Profile 库逐条比对学校/公司/项目名，不匹配触发防编造警告，含【待补】标记时阻止导出。支持 A4 精确预览、多格式导出、Web 表单材料填写与无文字层扫描件的 OCR 识别（需配置识别引擎）。提供 Windows 安装包、macOS dmg 与便携压缩包，另有只读在线演示。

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

- Fact ledger 事实台账：仅'确认'条目参与生成，含【待补】标记阻止导出
- 匹配分析输出五种结论类型，不带百分比，仅以结论为准
- 扫描件 OCR 可选识别引擎：Auto/仅 OCR/仅视觉，文本 PDF 走本地 pypdf 不出本机
- 简历照片最多 8 张，不发送给模型

## 适用场景

- 把分散在书签、多个'终版'文件和笔记里的求职材料集中管理
- 生成简历时防止模型编造不存在的学校/公司/项目经历
- 批量解析职位并让 AI 逐一分析匹配度排序
- 无文字层的证书扫描件识别成文本参与生成

## 场景标签

`OCR` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L14: **A local-first AI resume workbench: no account, no sign-in, and all data stays on your machine.**
> L56: A second problem matters more: **generative models polish wording and also fabricate.** The greatest risk in a resu
> L70: |💡 JD breakdown|Generates a structured summary of the requirements, the supporting quotes from the original posting

## 星数曲线

```mermaid
xychart-beta
    title "magicapple123/ResumeForge 星数(近 19 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 416 --> 478
    line [421, 423, 428, 433, 435, 439, 442, 445, 452, 457, 459, 462, 465, 466, 467, 468, 471, 472, 473]
```

2026-11-15 421 → 2026-12-14 473（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c4b572a9fdd4` · [字段定义](../../DATASET.md)*
