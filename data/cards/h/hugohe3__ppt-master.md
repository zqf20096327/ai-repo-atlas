# hugohe3/ppt-master

⭐ 87,798 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/hugohe3/ppt-master) · [官网](https://hugohe3.github.io/ppt-master-examples/) · 个人维护 · 中文 README

**AI agent 工作流：把文档或主题生成原生可编辑 PPTX**

以本地工作流（skill）形式运行在任何具备 agent 能力的 AI 工具内：用户给出主题或源文件，本地 Python 工具完成文本测量、图表/表格/地图生成、SVG 到 OOXML 的对账与渲染预览校验，最终导出可在 PowerPoint 中逐元素编辑的原生 .pptx（原生形状、母版、数据图表、OMML 公式、动画）。支持参考 .pptx 模板风格匹配、旧文件填充新内容、添加旁白与动画。需自行安装 Python 3.10–3.14 并 pip 安装依赖；流程本地运行，模型调用按用户所选 API 计费。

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

- 生成原生 PowerPoint 对象：母版、数据图表/表格、OMML 公式、OOXML 动画
- 支持 1–N 个参考 .pptx 的风格匹配与旧文件保留设计填新内容
- Quick Mode 一次生成，Guided Mode 提前确认约束
- 流程本地运行，数据不落第三方平台

## 适用场景

- 把 PDF/DOCX 报告转成可继续编辑的演示文稿
- 按公司既有 .pptx 模板风格生成新幻灯片
- 给已完成的 deck 批量加转场、动画和旁白

## 场景标签

 · 领域:办公/文档生成

## 证据(README 行号)

> L3: # PPT Master — AI generates native PowerPoint from any document
> L86: In practice, it runs as a workflow ("skill") inside any agent-capable AI tool: ask in chat — "make a deck from this
> L94: - **No platform lock-in** — bring your own agent and model. DeepSeek, Kimi, Gemini, GPT, and Claude all work, from 

## 星数曲线

```mermaid
xychart-beta
    title "hugohe3/ppt-master 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 80527 --> 88459
    line [81188, 81498, 81916, 82178, 82398, 82576, 82764, 83083, 83594, 83867, 84039, 84206, 84457, 84788, 84965, 85314, 85498, 85649, 85808, 86049, 86285, 86519, 86731, 86885, 87029, 87217, 87798]
```

2026-12-01 81,188 → 2026-12-31 87,798（+6,610）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `d37dbf90c36a` · [字段定义](../../DATASET.md)*
