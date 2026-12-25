# JouleDown/BimDown

⭐ 21 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/JouleDown/BimDown) · [官网](https://bim.jouledown.com) · 个人维护 · 中文 README

**面向人类与 AI agent 的纯文本 BIM 建筑模型格式及配套 CLI**

定义一种开放纯文本 BIM 格式：建筑模型存为按楼层组织的 CSV 属性表与 GeoJSON 几何文件，人和 AI agent 都可直接读写、做行级 diff、用 SQL 查询。仓库提供 bimdown CLI（校验、构建、渲染 PNG/SVG、DuckDB SQL 查询、IFC2x3/4/4x3 导入）、浏览器 2D/3D 编辑器、Revit 2025+ 双向同步插件，以及面向 Claude Code、Codex、Cursor 等编码 agent 的技能文件。另有免费 web 应用，可从文本、草图或照片生成可编辑模型。定位 LOD 200 轻量级，不替代 Revit 与 IFC。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 建筑为 CSV+GeoJSON 文件夹，支持 Git 行级 diff 与合并
- bimdown query 将模型载入内存 DuckDB 用标准 SQL 查询
- CLI 支持 IFC2x3/IFC4/IFC4x3 导入，编辑器导出 IFC/glTF/DXF/PDF
- 提供 agent skill，供 Claude Code、Codex、Cursor 等直接建模并校验渲染

## 适用场景

- 让编码 agent 按自然语言绘制户型并自动校验渲染
- 把既有 IFC 或 Revit 模型转成纯文本做 Git 版本管理
- 对建筑模型跑 SQL 查询（如找所有厚度超 0.3m 的墙）
- 早期方案阶段在浏览器中编辑并导出平立剖面与 IFC

## 场景标签

 · 领域:建筑设计/BIM 数据格式与工具

## 证据(README 行号)

> L13: This repository holds the format spec, the `bimdown` CLI (validate, build, render, SQL query, IFC import), the brow
> L63: BimDown works with any agent that reads skills or custom instructions: **Claude Code**, **Codex**, **Cursor**, **Ge
> L225: - AI agents to read, write and reason about building data directly

## 星数曲线

```mermaid
xychart-beta
    title "JouleDown/BimDown 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-18 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6cb736ddec6e` · [字段定义](../../DATASET.md)*
