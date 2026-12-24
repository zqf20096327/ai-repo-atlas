# bugkeep/ai-draw

⭐ 994 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bugkeep/ai-draw) · 个人维护 · 中文 README

**对话生成与手绘结合的自托管 Excalidraw 绘图应用**

自托管绘图应用：通过自然语言对话生成流程图、插画等，在 Excalidraw 画布上手动拖拽编辑，再让 agent 继续修改，标签、箭头与笔迹保持可编辑。每个画布有独立对话与撤销历史；主 agent 可直接编辑形状/文字/连接线，手绘部分分配给带私有草稿的子 agent，人工与 agent 编辑共享同一版本化文档。需 Python 3.11+、Node.js 20.19+ 及支持图像输入和工具调用的模型；导出支持 Excalidraw/SVG/PNG/JPG/WebP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话生成图形，结果在 Excalidraw 画布上保持可编辑
- 子 agent 私有草稿协作手绘，预览-修订-应用的工作流
- 人工编辑与 agent 操作共用同一版本化文档
- 多格式导出（Excalidraw/SVG/PNG/JPG/WebP）

## 适用场景

- 用自然语言生成并迭代科研流程图
- 对话绘制插画后在画布上手动微调
- 自托管环境下的文字转图表工具

## 场景标签

`科研工具` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L17: **ai-draw** is a self-hosted drawing app. Ask for a flowchart, drag a box into place, then ask the agent to add a f
> L71: 1. Open **Settings** (`设置`). Choose a provider, enter the model ID and supply the endpoint and credentials it needs

## 星数曲线

```mermaid
xychart-beta
    title "bugkeep/ai-draw 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-17", "2026-12-24"]
    y-axis "stars" 987 --> 995
    line [989, 988, 990, 991, 992, 993, 994, 994]
```

2026-11-25 989 → 2026-12-24 994（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `fb0bbd248c57` · [字段定义](../../DATASET.md)*
