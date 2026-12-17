# daugf2527/maiyulao-cad

⭐ 114 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/daugf2527/maiyulao-cad) · [官网](https://github.com/daugf2527/maiyulao-cad) · 个人维护 · 中文 README

**给 AI Agent 提供免 AutoCAD/ODA 的 DWG/DXF 解析与 MCP 工具**

纯 Rust 实现的 CAD 引擎与 MCP 服务器：直接读取二进制 DWG（R12–R2018+/AC1009–AC1032）与 DXF，无需 AutoCAD、ODA 或 Python/Qt 依赖，输出约 19MB 独立二进制（仅依赖 libc/libm）。提供 inspect/query/measure/render/audit/diff/annotate 七个 CLI 与 MCP 动词，覆盖 BOM 算量、闭合房间面积、版本红线对比、DWG 转 PDF/SVG 与 GIS 瓦片导出，并以 stdio/HTTP MCP 服务器与 Python/Node SDK 供 Claude Code、Cursor 等 AI 工具接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust ~19MB 独立二进制直接解析二进制 DWG/DXF，无需 AutoCAD/ODA/Xvfb
- 7 个 CLI 与 MCP 动词（inspect/query/measure/render/audit/diff/annotate）
- MCP Server（stdio/streamable-http）与 FastAPI 微服务、Python/Node SDK
- 结构化 JSON 抽取、尺寸篡改审计、版本云线 diff 与 BOM 算量导出 CSV

## 适用场景

- 让 Claude Code/Cursor 通过 MCP 读取 DWG 图纸做算量与审图
- 免 AutoCAD 批量把 DWG 转成可检索 PDF/SVG
- 对比图纸版本差异并生成红线标记
- 从施工图提取表格、尺寸与图层为 JSON 供 LLM 使用

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: **Zero-AutoCAD · Zero-ODA · Pure-Rust CAD (`.dwg` / `.dxf`) Engine & MCP Server for AI Agents**
> L46:  - **7 Orthogonal CLI & Default MCP Verbs** (`inspect`, `query`, `measure`, `render`, `audit`, `diff`, `annotate`) 
> L59: - **AI Agent Ready**: Native **MCP Server** (`stdio` / `streamable-http`) and process-isolated **FastAPI** microser

## 星数曲线

```mermaid
xychart-beta
    title "daugf2527/maiyulao-cad 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 20 --> 122
    line [28, 46, 48, 50, 56, 114]
```

2026-12-10 28 → 2026-12-17 114（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `dbdd0026ccd6` · [字段定义](../../DATASET.md)*
