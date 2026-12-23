# hugohe3/ppt-master

⭐ 86,285 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/hugohe3/ppt-master) · [官网](https://hugohe3.github.io/ppt-master-examples/) · 个人维护 · 中文 README

**给需要做 PPT 的用户：AI 把文档或主题转成原生可编辑 .pptx**

以本地工作流（"skill"）形式运行在任意支持 agent 的 AI 工具内，用户提供主题或源文件后，本地 Python 幻灯引擎完成单次生成：分析来源、撰写幻灯、校验渲染预览并导出可编辑 .pptx。输出为真正的 PowerPoint 对象模型：原生形状、主题与母版、带数据支撑的图表与表格、OMML 公式及 OOXML 动画。支持 1–N 个参考 .pptx 风格匹配、既有模板填充与旁白音频。数据本地处理，成本仅为模型调用；亦可选择 Guided Mode 先确认约束。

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

- 本地 Python 引擎生成原生 PowerPoint 对象（形状/母版/图表/公式/OOXML 动画）
- Quick Mode 一次生成，Guided Mode 支持先确认约束或审阅大纲
- 支持匹配 1–N 个参考 .pptx 的风格与布局，及向已有 .pptx 填充新内容
- 39 种数据图表/信息图/地图生成器，发布前运行草稿渲染校验

## 适用场景

- 把 PDF 或 DOCX 资料一键转成可在 PowerPoint 里继续编辑的演示文稿
- 按既有 .pptx 模板风格生成新 deck 而不混入旧内容
- 给已完成的 deck 添加原生切换、动画与旁白音频

## 场景标签

 · 领域:办公/演示文稿生成

## 证据(README 行号)

> L48: > **Editable is already table stakes — what sets PPT Master apart is native depth.** It delivers a real PowerPoint:
> L83: In practice, it runs as a workflow ("skill") inside any agent-capable AI tool: ask in chat — "make a deck from this
> L91: - **No platform lock-in** — bring your own agent and model. DeepSeek, Kimi, Gemini, GPT, and Claude all work, from 

## 星数曲线

```mermaid
xychart-beta
    title "hugohe3/ppt-master 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 78567 --> 86986
    line [79268, 79579, 80187, 80496, 80773, 80964, 81188, 81498, 81916, 82178, 82398, 82576, 82764, 83083, 83594, 83867, 84039, 84206, 84457, 84788, 84965, 85314, 85498, 85649, 85808, 86049, 86285]
```

2026-11-24 79,268 → 2026-12-23 86,285（+7,017）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `4e91570053d4` · [字段定义](../../DATASET.md)*
