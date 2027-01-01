# doITmagic/rag-code-mcp

⭐ 56 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/doITmagic/rag-code-mcp) · [官网](https://doitmagic.github.io/rag-code-mcp/) · 个人维护

**本地 MCP 服务器：为 AI 编码助手提供语义代码导航**

以 MCP 服务器形式在本地索引项目代码，提供 7 个 rag_ 前缀工具：语义搜索、符号引用查找、最多四层调用层级、包导出列表、文件大纲读取、重建索引与服务器信息。嵌入模型通过自带的 llama.cpp 在本机运行，索引为每项目一个 SQLite 文件，无需 Docker、数据库服务器或 API key。安装器覆盖 Linux/macOS/Windows 二进制与源码构建，自动为检测到的客户端写入 MCP 配置。支持 Go、PHP/Python、JS/TS/Vue、GDScript 与 HTML 等语言。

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

- 7 个 MCP 工具：语义搜索、引用、调用层级、包导出、文件上下文等
- 内置 llama.cpp 嵌入与 SQLite 索引，100% 本地运行，无需 Docker 或 Ollama
- 支持 Go/PHP/Python/JS/TS/Vue/GDScript/HTML 等 6 类语言及文档文件
- 附带 ragcode 命令行，一次调用查询多个符号

## 适用场景

- 在大型代码库中让 AI 助手回答谁调用此方法、哪些类型实现此接口
- 用自然语言描述定位不知名称的代码
- 在终端直接查询符号代码、引用与调用者

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L10: RagCode helps an AI coding assistant find its way around your code. It indexes
> L16: It is an MCP server, so it works with Claude
> L19: project. The embedding model is small and runs locally through

## 星数曲线

```mermaid
xychart-beta
    title "doITmagic/rag-code-mcp 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-12-02 56 → 2027-01-01 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `0dba8d3e71ce` · [字段定义](../../DATASET.md)*
