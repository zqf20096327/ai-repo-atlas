# JouleDown/BimDown

⭐ 21 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/JouleDown/BimDown) · [官网](https://bim.jouledown.com) · 个人维护 · 中文 README

**供人与 AI 代理读写查询的开源纯文本 BIM 建筑模型格式**

定义一种纯文本 BIM 格式：建筑模型以按楼层组织的 CSV 属性表加 GeoJSON/SVG 几何文件表示，可用 Git 做行级 diff、用 DuckDB 做 SQL 查询。仓库包含格式规范、bimdown CLI（校验、渲染、SQL 查询、IFC 导入）、浏览器 2D/3D 编辑器、Revit 2025+ 双向同步插件，以及面向 Claude Code/Codex/Cursor 等编码代理的技能文件。格式约为 LOD 200 轻量级别，面向早期设计与既有建筑记录；与 IFC 保持转换互通而非替代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 建筑模型为 CSV + GeoJSON/SVG 文本文件，支持 Git 行级 diff 与合并
- CLI 将模型载入 DuckDB，支持标准 SQL 查询与 PNG/SVG 渲染
- 提供 agent 技能，供 Claude Code、Codex、Cursor、Gemini CLI 等编码代理建模
- 支持 IFC2x3/IFC4 导入导出及 Revit 2025+ 插件双向同步

## 适用场景

- 让编码代理直接读写、修改建筑模型并渲染图纸检查结果
- 对建筑模型做 SQL 查询（如找出所有厚度大于 0.3m 的墙）
- 在 Git 中版本化管理建筑模型并审查变更
- 在自有工具链间以轻量格式交换 BIM 数据，或与 Revit 往返同步

## 场景标签

 · 领域:建筑/工程（AEC）/BIM 数据格式

## 证据(README 行号)

> L3: # BimDown: an open, plain-text BIM format for people and AI agents
> L13: This repository holds the format spec, the `bimdown` CLI (validate, build, render, SQL query, IFC import), the brow
> L61: ## Use with AI agents

## 星数曲线

```mermaid
xychart-beta
    title "JouleDown/BimDown 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-18 21 → 2026-12-19 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8eddd7c64a3d` · [字段定义](../../DATASET.md)*
