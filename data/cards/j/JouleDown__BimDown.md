# JouleDown/BimDown

⭐ 21 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/JouleDown/BimDown) · [官网](https://bim.jouledown.com) · 组织维护 · 中文 README

**给建筑师与 AI agent 的开放纯文本 BIM 文件格式及配套工具链**

BimDown 定义一种开放纯文本 BIM 格式：建筑模型为按楼层组织的 CSV 属性表加 GeoJSON 几何文件夹，人和 AI agent 均可读取、编辑、diff 并用 SQL 查询。仓库包含格式规范、bimdown CLI（validate/build/render/SQL 查询/IFC 导入）、浏览器 2D/3D 编辑器、Revit 2025+ 双向同步插件，以及面向 Claude Code、Codex、Cursor 等 agent 的技能文件；另提供免费 web 应用，从文本/草图/照片生成可编辑模型并导出图纸与 IFC。格式约 LOD 200 级别，README 声明不替代 Revit 或 IFC。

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

- 模型为 CSV + GeoJSON 文本文件夹，支持 Git 行级 diff 与 merge
- CLI 将模型载入 DuckDB，支持标准 SQL 查询与 PNG/SVG 渲染
- 导入 IFC2x3/IFC4/IFC4x3，编辑器导出 IFC/glTF/DXF/PDF
- 提供 agent skill，供 Claude Code、Codex、Cursor、Gemini CLI 等使用

## 适用场景

- 让 AI agent 按文字描述绘制户型并自动校验渲染
- 用 Git 对建筑模型做版本控制与可读 diff 审查
- 用 SQL 查询构件（如找出厚度大于 0.3m 的墙）
- 在 Revit 与轻量文本格式之间双向同步项目

## 场景标签

 · 领域:建筑/AEC 软件与数据格式

## 证据(README 行号)

> L11: **BimDown is an open, plain-text BIM format: a building is a folder of CSV attribute tables and GeoJSON geometry, o
> L13: This repository holds the format spec, the `bimdown` CLI (validate, build, render, SQL query, IFC import), the brow
> L21: - **Let an AI agent build or edit the model**: install the agent skill and ask Claude Code, Codex, Cursor or Gemini

## 星数曲线

```mermaid
xychart-beta
    title "JouleDown/BimDown 星数(近 2 点)"
    x-axis ["2026-12-18", "2027-01-02"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-18 21 → 2027-01-02 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `48e7b3771140` · [字段定义](../../DATASET.md)*
