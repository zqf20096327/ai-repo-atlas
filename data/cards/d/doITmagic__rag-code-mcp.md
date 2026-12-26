# doITmagic/rag-code-mcp

⭐ 56 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/doITmagic/rag-code-mcp) · [官网](https://doitmagic.github.io/rag-code-mcp/) · 个人维护

**本地语义代码导航 MCP 服务器：为 AI 编码助手提供检索与调用链**

一个 MCP 服务器，在本机索引项目并回答语义代码问题：符号搜索、用法查找、最多四层调用层级、包导出与文件上下文，返回精确的符号、文件与行号。支持 Go、PHP/Laravel、Python、JS/TS/Vue、GDScript 和 HTML 等语言的语法解析（如路由、接口实现、Vue 模板）。嵌入模型通过 llama.cpp 本地运行，索引存于每项目一个 SQLite 文件，无需 Docker、数据库服务器或 API key。提供 Linux/macOS/Windows 安装包与源码构建，安装器自动写入已发现客户端的 MCP 配置。限制：固定文本搜索不如 grep，20,000 文件默认上限，工具描述占用助手上下文。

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

- 7 个 rag_* MCP 工具：搜索、用法、调用层级、包导出、文件上下文、索引、服务器信息
- 内置 llama.cpp 嵌入模型与 SQLite 索引，全部本地运行，无需 Docker/Ollama/API key
- 支持 14 个客户端自动配置（Claude Code、Cursor、VS Code Copilot、Codex、Gemini CLI 等）
- 凭据类文件（.env、*.pem、id_rsa 等）永不索引

## 适用场景

- 让 AI 编码助手在大项目中定位语义相关代码而无需逐个打开文件
- 查询接口的实现类型、函数调用者与被调用关系
- 代码不出本机的隐私敏感环境下做语义代码检索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L16: It is an MCP server, so it works with Claude
> L18: nine other clients. The index is one SQLite file per
> L19: project. The embedding model is small and runs locally through

## 星数曲线

```mermaid
xychart-beta
    title "doITmagic/rag-code-mcp 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-11-27 56 → 2026-12-26 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5700f8c32ccc` · [字段定义](../../DATASET.md)*
