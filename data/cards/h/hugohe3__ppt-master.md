# hugohe3/ppt-master

⭐ 87,217 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hugohe3/ppt-master) · [官网](https://hugohe3.github.io/ppt-master-examples/) · 个人维护 · 中文 README

**让开发者在本地把文档或主题生成为可编辑原生 PPTX 的工作流**

一个在支持 agent 的 AI 工具内运行的本地工作流（skill）：将主题或源文件（PDF/DOCX/网页）经 AI 分析、逐页 SVG 排版、本地 Python 文本测量与图表/表格生成、渲染校验后导出为原生可编辑的 .pptx。支持自定义 .pptx 模板匹配、参考稿风格匹配、为已有幻灯片添加原生动画与旁白。数据本地处理，模型与 agent 工具由用户自选。需要 Python 3.10–3.14 环境。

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

- 生成原生可编辑 PPTX：主题/母版、原生形状、数据图表表格、OMML 公式、OOXML 动画
- 单次直出（Quick Mode）或先确认约束（Guided Mode）两种工作模式
- 支持 1–N 个参考 .pptx 的风格/布局匹配与模板填充
- 本地运行：除模型调用外流水线在本机执行

## 适用场景

- 把 PDF/DOCX 文档快速转成可继续编辑的 PPT
- 用已有 .pptx 模板生成风格一致的新演示文稿
- 给成品幻灯片补充原生转场、动画和旁白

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
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 80148 --> 87654
    line [80773, 80964, 81188, 81498, 81916, 82178, 82398, 82576, 82764, 83083, 83594, 83867, 84039, 84206, 84457, 84788, 84965, 85314, 85498, 85649, 85808, 86049, 86285, 86519, 86731, 86885, 87029]
```

2026-11-28 80,773 → 2026-12-27 87,029（+6,256）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `16d2fb007625` · [字段定义](../../DATASET.md)*
