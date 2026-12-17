# hugohe3/ppt-master

⭐ 85,314 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/hugohe3/ppt-master) · [官网](https://hugohe3.github.io/ppt-master-examples/) · 个人维护 · 中文 README

**让 AI 把文档或主题生成原生可编辑的 PowerPoint 演示文稿**

以工作流（skill）形式运行于任何具备 agent 能力的 AI 工具中的本地管线：接收主题或源文件（PDF、DOCX、网页等），在本地完成分析、结构与逐页设计，生成原生可编辑的 .pptx，含幻灯片母版、原生形状、数据驱动的图表与表格、切换与动画，并支持从演讲者备注生成旁白音频、从参考材料提炼可复用模板。作者为财务背景个人开发者；仅依赖 Python 3.10–3.14 与 requirements.txt，数据默认留在本地，token 成本由用户自付，高 token 消耗是其声明的设计权衡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 36,25 位贡献者
- 涨星:近 1 天 **+511**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800

## 能力要点

- 生成真实 PowerPoint 对象模型的原生形状、母版与数据图表
- 从演讲者备注生成音频旁白
- 支持用户自有 .pptx 模板并保留原设计填充新内容
- 在任意 agent 型 AI 工具（Claude Code、Gemini CLI、Cursor 等）内运行

## 适用场景

- 把论文或报告 PDF 一句话转成可继续编辑的演示文稿
- 按公司自有 .pptx 模板批量填充新内容
- 为成稿添加原生切换、动画与旁白

## 场景标签

 · 领域:办公自动化/演示文稿生成

## 证据(README 行号)

> L45: > **Editable is already table stakes — what sets PPT Master apart is native depth.** It delivers a real PowerPoint:
> L70: In practice, it runs as a workflow ("skill") inside any agent-capable AI tool: ask in chat — "make a deck from this
> L126: **All you need to install is Python 3.10–3.14.** Everything else comes with one line — `pip install -r requirement

## 星数曲线

```mermaid
xychart-beta
    title "hugohe3/ppt-master 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 77223 --> 85668
    line [77926, 78284, 78605, 78860, 79068, 79268, 79579, 80187, 80496, 80773, 80964, 81188, 81498, 81916, 82178, 82398, 82576, 82764, 83083, 83594, 83867, 84039, 84206, 84457, 84788, 84965]
```

2026-11-18 77,926 → 2026-12-17 84,965（+7,039）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `7676ea1c9456` · [字段定义](../../DATASET.md)*
