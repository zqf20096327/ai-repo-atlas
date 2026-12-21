# JouleDown/BimDown

⭐ 21 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/JouleDown/BimDown) · [官网](https://bim.jouledown.com) · 组织维护 · 中文 README

**人与 AI 代理可读写的纯文本 BIM 建筑模型格式及配套工具链**

定义一种开放纯文本 BIM 格式：建筑模型由每层一个文件夹的 CSV 属性表与 GeoJSON 几何组成，可被人、脚本和 AI 代理读取、编辑、diff 并用 SQL 查询（内嵌 DuckDB）。仓库包含格式规范、bimdown CLI（validate/build/render/查询/IFC 导入）、浏览器 2D/3D 编辑器、Revit 2025+ 双向同步插件，以及面向 Claude Code、Codex、Cursor 等编码代理的技能文件。格式与工具 MIT 许可；另有免费 Web 应用可从文本/草图/照片生成模型。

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

## 能力要点

- 建筑模型为 CSV + GeoJSON 文本文件夹，Git 可做行级 diff
- bimdown query 将模型载入 DuckDB，用标准 SQL 查询几何与属性
- CLI 支持 IFC2x3/IFC4 导入，编辑器导出 IFC/glTF/DXF/PDF
- 提供 agent skill，供 Claude Code/Codex/Cursor/Gemini CLI 等直接读写模型

## 适用场景

- 让 AI 编码代理根据文字描述绘制并校验楼层平面
- 建筑模型纳入 Git 版本控制并做行级差异审查
- 把 IFC 或 Revit 模型转换为轻量格式做早期设计与查询
- 在浏览器中打开本地项目文件夹进行 2D/3D 编辑

## 场景标签

 · 领域:建筑信息建模（AEC）/数据格式

## 证据(README 行号)

> L11: **BimDown is an open, plain-text BIM format: a building is a folder of CSV attribute tables and GeoJSON geometry, o
> L13: This repository holds the format spec, the `bimdown` CLI (validate, build, render, SQL query, IFC import), the brow
> L61: ## Use with AI agents

## 星数曲线

```mermaid
xychart-beta
    title "JouleDown/BimDown 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-18 21 → 2026-12-21 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e8aa1c7f5b4e` · [字段定义](../../DATASET.md)*
