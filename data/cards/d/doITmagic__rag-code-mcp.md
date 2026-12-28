# doITmagic/rag-code-mcp

⭐ 56 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/doITmagic/rag-code-mcp) · [官网](https://doitmagic.github.io/rag-code-mcp/) · 个人维护

**本地化 MCP 服务器：为 AI 编码助手提供代码语义导航**

在用户机器上索引项目并回答符号级问题的 MCP 服务器：支持语义搜索、符号使用处查找、调用层级（四层）、包导出与文件大纲查询，覆盖 Go、PHP/Laravel、Python、JS/TS/Vue、GDScript 与 HTML。索引为每项目一个 SQLite 文件，嵌入模型经内置下载的 llama.cpp 本地运行，无 Docker、数据库服务器或 API key。安装器自动配置 14 种 MCP 客户端条目，支持每日自动更新与卸载清理。含凭据类文件（.env、*.pem 等）不被索引。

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

- 7 个 rag_ 前缀 MCP 工具：搜索、用法、调用层级、导出、文件上下文等
- 嵌入模型经 llama.cpp 本地运行，索引为内嵌 SQLite，无需 Docker/API key
- 安装器自动检测并配置 14 种 MCP 客户端，支持 HTTP 或 stdio 传输
- 凭据类文件按文件名过滤，永不索引

## 适用场景

- 在大型代码库中问 AI 助手"谁调用了这个方法"或"哪些类型实现了该接口"
- 用自然语言描述功能来定位不记得名字的代码
- 需要代码与索引全部留在本机的隐私场景

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L16: It is an MCP server, so it works with Claude
> L21: starts by itself. You do not need Docker, a database server or an API key.

## 星数曲线

```mermaid
xychart-beta
    title "doITmagic/rag-code-mcp 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-11-29 56 → 2026-12-28 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `31a875d38af8` · [字段定义](../../DATASET.md)*
