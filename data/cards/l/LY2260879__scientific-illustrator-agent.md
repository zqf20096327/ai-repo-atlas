# LY2260879/scientific-illustrator-agent

⭐ 378 · Python · 推送 2026-12-31 · [GitHub](https://github.com/LY2260879/scientific-illustrator-agent) · 个人维护 · 中文 README

**为科研人员在 Adobe Illustrator 中生成可编辑科学插图的 Agent Skill**

以 Agent Skill 形式运行的绘图工具：Agent 解析描述或参考图，生成 FigureSpec 场景与编辑计划，通过 COM（Windows）或 AppleScript 桥（macOS）驱动本地已安装的 Adobe Illustrator，输出含原生路径、分组与文本的 .ai/.png 文件。提供三种绘制模式（SVG 源顺序逐步绘制、2–30 个彩色光标的多光标批量绘制、实验性 Pen 模式仅限 Windows）。CLI 自身不含 OCR 或语言模型；图件的科学含义与视觉保真需人工复核。macOS 需含 AppleScript 桥的检出，v0.5.0 归档不含该桥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 输出 Adobe Illustrator 原生路径、分组与文本，逐标签可编辑
- 多光标模式支持 2–30 个彩色光标分批绘制展示过程
- 交付验证流程：preflight 校验与 delivery audit 证据检查
- Windows 离线测试矩阵覆盖 Python 3.9 与 3.12

## 适用场景

- 为论文绘制保持可编辑文本与路径的工作流程图
- 从参考图重建图形摘要并微调单个标签
- 以逐步/多光标模式录制插图绘制过程用于展示

## 场景标签

`科研工具` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Create editable scientific figures in Adobe Illustrator on Windows and macOS.** With semantic vector reconstructio
> L21: ## How It Works · 工作原理
> L30: Prepare the edit plan before formal rendering. A quick preview can omit that step. For native multi-cursor jobs ret

## 星数曲线

```mermaid
xychart-beta
    title "LY2260879/scientific-illustrator-agent 星数(近 19 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 292 --> 385
    line [299, 303, 306, 307, 310, 312, 316, 319, 327, 332, 344, 348, 351, 354, 359, 364, 369, 377, 378]
```

2026-12-10 299 → 2027-01-01 378（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b501f3f3079c` · [字段定义](../../DATASET.md)*
