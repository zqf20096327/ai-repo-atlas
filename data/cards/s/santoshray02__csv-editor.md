# santoshray02/csv-editor

⭐ 25 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/santoshray02/csv-editor) · [官网](https://santoshray02.github.io/csv-editor/) · 个人维护

**给 AI 助手提供带会话/撤销/自动保存的 CSV 编辑 MCP 服务器**

基于 FastMCP 与 pandas 构建的 MCP 服务器，向 MCP 客户端暴露 40 个工具，覆盖 CSV/TSV/Excel/Parquet/JSON 的加载与导出、行过滤排序、列变换、去重与缺失值处理、统计与相关性分析、离群点检测、schema 校验与质量评分。支持多会话隔离、逐步 undo/redo、可选自动保存（带备份策略），文件操作沙箱化并含 SSRF 防护；通过 stdio 或 HTTP transport 运行，README 给出 uv、Smithery 等安装方式与各客户端配置入口。文件规模上限默认 1 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40 个 pandas 实现的 MCP 工具，含编辑、分析、校验三类
- 会话状态管理：多会话隔离、逐步 undo/redo、操作历史导出
- 自动保存策略（overwrite/backup/versioned）与时间戳备份
- 沙箱目录限制与 SSRF 防护等安全机制（v2.1.0）

## 适用场景

- 让 Claude Desktop 或 Cursor 直接编辑和清洗 CSV 数据
- 在对话中完成过滤、透视、统计等数据操作并保留撤销记录
- 对导入数据做 schema 校验与质量评分

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: **Stateful CSV editing for AI assistants.** CSV Editor is an MCP server that gives Claude, ChatGPT, Cursor, Windsur
> L71: CSV Editor bridges this gap by providing AI assistants with 40 specialized tools for CSV operations, turning them i
> L139: Any MCP-capable client works with stdio transport. See MCP_CONFIG.md for per-client setup.

## 星数曲线

```mermaid
xychart-beta
    title "santoshray02/csv-editor 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-23 25 → 2026-12-22 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f3b985914e7c` · [字段定义](../../DATASET.md)*
