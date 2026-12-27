# JouleDown/BimDown

⭐ 21 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/JouleDown/BimDown) · [官网](https://bim.jouledown.com) · 组织维护 · 中文 README

**供建筑师与 AI agent 使用的纯文本 BIM 开放格式**

定义一种开放的纯文本 BIM 格式：建筑模型由按楼层组织的 CSV 属性表与 GeoJSON 几何文件构成，人和 AI agent 均可直接读取、编辑、diff 并用 SQL 查询。仓库提供格式规范、bimdown CLI（校验、构建、渲染、DuckDB SQL 查询、IFC 导入）、浏览器 2D/3D 编辑器、Revit 2025+ 双向同步插件，以及供 Claude Code、Codex、Cursor 等编码 agent 使用的技能文件；另有一个基于该格式的免费 web 应用，可从文本、草图或照片生成模型。格式定位 LOD 200，不替代 Revit 与 IFC。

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

- 建筑模型为 CSV + GeoJSON 文件夹结构，支持 Git 行级 diff 与合并
- bimdown query 将模型载入 DuckDB，用标准 SQL 查询几何计算字段
- agent skill 支持 Claude Code、Codex、Cursor、Gemini CLI 等编码 agent
- IFC2x3/IFC4/IFC4x3 导入，编辑器导出 IFC、glTF、DXF、PDF，Revit 2025+ 往返同步

## 适用场景

- 让 AI agent 根据文字描述或现场照片生成可编辑的建筑模型
- 对建筑模型做 Git 版本管理与 SQL 查询
- 在 Revit 与轻量格式之间往返导出并编辑后回导
- 早期设计阶段以文本方式建模并渲染平面图检查

## 场景标签

 · 领域:建筑/AEC 数据格式与工具

## 证据(README 行号)

> L11: **BimDown is an open, plain-text BIM format: a building is a folder of CSV attribute tables and GeoJSON geometry, o
> L63: BimDown works with any agent that reads skills or custom instructions: **Claude Code**, **Codex**, **Cursor**, **Ge
> L22: - **Query a building with SQL**: `bimdown query` loads the model into DuckDB, with lengths, areas and bounding boxe

## 星数曲线

```mermaid
xychart-beta
    title "JouleDown/BimDown 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-27"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-18 21 → 2026-12-27 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9c385cf9a908` · [字段定义](../../DATASET.md)*
