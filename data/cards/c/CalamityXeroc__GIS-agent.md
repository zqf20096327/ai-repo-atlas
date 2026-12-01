# CalamityXeroc/GIS-agent

⭐ 45 · Python · 推送 2026-11-26 · [GitHub](https://github.com/CalamityXeroc/GIS-agent) · [官网](https://www.bst-note.top/gis-agent) · 个人维护 · 中文 README

**GIS 智能体框架：自然语言指令产出可验收的地图与数据成果**

面向 ArcGIS Pro 工作流的任务求解 CLI：以单一有界「观察-决策-执行」循环加原生 tool calling 与代码自修复，把自然语言指令转成 GIS 交付物（图层处理、制图、导出 JPG/PNG、可编辑 .aprx）。关键机制包括强制验收断言、47 个带校验的配方、`distill` 配方沉淀、trace 与断点续跑、本机 Web GIS 工作台。缺 ArcGIS Pro 也能浏览与规划，只有真实 GP 处理需 ArcPy；GDAL 为可选后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 有界观察-决策-执行循环，含预算、验收与失败自动修复
- rules-based 制图引擎，交付可编辑 .aprx 并做版面体检
- 47 个带 validation 断言的配方，支持 distill 沉淀复用
- Web GIS 工作台：目录树、图层栈、地图与属性表

## 适用场景

- 用自然语言合并图层并导出专题地图
- 批量做投影、缓冲、空间连接、核密度等 GIS 分析
- 在 Web 工作台浏览 .gdb 数据并调整符号化
- 追踪每次 run 的 trace 与耗时用量报告

## 场景标签

`Agent 框架` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L3: 面向 ArcGIS Pro 工作流的通用 GIS 任务求解平台脚手架。
> L188:    You: 合并这些图层并制作地图
> L261: 如果你希望输出真实 GIS 成果（如 `.gdb`、地图导出 JPG/PNG），请使用 ArcGIS Pro Python 环境。

## 星数曲线

```mermaid
xychart-beta
    title "CalamityXeroc/GIS-agent 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-26", "2026-11-27", "2026-12-01"]
    y-axis "stars" 35 --> 46
    line [37, 38, 39, 36, 41, 42, 44, 45, 45]
```

2026-10-29 37 → 2026-12-01 45（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `0f1921818fdc` · [字段定义](../../DATASET.md)*
