# CalamityXeroc/GIS-agent

⭐ 46 · Python · 推送 2026-12-01 · [GitHub](https://github.com/CalamityXeroc/GIS-agent) · [官网](https://www.bst-note.top/gis-agent) · 个人维护 · 中文 README

**用自然语言指令驱动 ArcGIS Pro 完成数据处理与制图的智能体框架**

基于 ArcGIS Pro 3.7 的 arcpy（可加装 GDAL 可选后端）的开源 GIS 智能体框架，核心是单一有界的「观察-决策-执行」循环：把自然语言指令转成可验收清单，经数据扫描、处理、符号化到地图导出与可编辑 .aprx，验收不通过不算完成。机制上提供代码自修复、模型熔断与 fallback、47 个带断言的配方、配方沉淀（distill）、trace 可回放、ask_user 暂停后续跑，并附 Vite+React+MapLibre 的本机 Web 工作台。无 ArcGIS Pro 时仍可浏览数据与规划，仅不能执行真实 GIS 处理。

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

- 有界观察-决策-执行循环 + 原生 tool calling + 代码自修复 + 强制验收
- 47 个配方（投影/缓冲/空间连接/核密度等）且可经 giscli distill 沉淀复用
- 本机 Web GIS 工作台：目录树/图层栈/地图/属性表/栅格拉伸上图
- 每次 run 落 trace（jsonl/md）支持回放、耗时与 token 用量统计

## 适用场景

- 用自然语言合并图层并导出专题地图
- 对 shapefile/gdb/tif 数据做批量处理与空间分析
- 在 Web 工作台浏览、符号化并检查 GIS 数据资产

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: 面向 ArcGIS Pro 工作流的通用 GIS 任务求解平台脚手架。
> L9: 单一引擎：**有界观察-决策-执行循环** + 原生 tool calling + 代码自修复 + 强制验收。
> L31: 需求抽取（任务书 → 可验收清单）

## 星数曲线

```mermaid
xychart-beta
    title "CalamityXeroc/GIS-agent 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-18", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-07"]
    y-axis "stars" 35 --> 47
    line [36, 41, 42, 44, 45, 46, 46]
```

2026-11-07 36 → 2026-12-07 46（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `9c337b135f50` · [字段定义](../../DATASET.md)*
