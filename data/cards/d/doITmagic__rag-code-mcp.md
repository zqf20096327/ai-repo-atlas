# doITmagic/rag-code-mcp

⭐ 56 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/doITmagic/rag-code-mcp) · [官网](https://doitmagic.github.io/rag-code-mcp/) · 组织维护

**面向 AI 编码助手的本地代码语义检索 MCP 服务器**

以 MCP 服务器形式运行的代码导航工具：为 Claude Code、Cursor、Copilot 等客户端提供语义搜索、符号用法、调用层级与包导出查询，覆盖 Go、PHP/Laravel、Python、JS/TS/Vue、GDScript 与 HTML。索引与嵌入模型全部在本机运行，内置 llama.cpp 嵌入与 SQLite 索引，无需 Docker、数据库或 API key；安装器自动配置检测到的客户端并提供 `ragcode` 终端命令。限制：Linux/macOS/Windows（无 ARM Windows），首次索引需下载约 310 MB 模型，索引上限默认 20,000 文件，数据库中的内容（如 WordPress 页面）不读取。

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

- 语义、关键词与精确文本三路混合搜索，支持接口/基类调用解析
- 100% 本地：内置 llama.cpp 嵌入与嵌入式 SQLite 索引，无需 Docker/Ollama/API key
- 框架感知：Laravel 路由与 Blade、WordPress hooks、Vue/Nuxt、Go 路由、Godot 场景
- 7 个 MCP 工具与 `ragcode` 终端命令，文件保存时增量更新索引

## 适用场景

- 让 AI 助手直接回答“谁调用了这个方法”“改这个接口会破坏什么”
- 大型项目中降低助手读取文件与 token 消耗
- 代码不出本机的隐私敏感环境下的代码检索
- 在 Laravel/WordPress/Vue 等框架项目中定位路由、视图与 hook

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L12: RagCode lets your AI assistant look things up in your code, instead of reading file
> L42: It works with Claude Code, Cursor, VS Code with Copilot, Codex, Gemini CLI and
> L151: The server speaks MCP over stdio, or over HTTP with `-http 127.0.0.1:39000`

## 星数曲线

```mermaid
xychart-beta
    title "doITmagic/rag-code-mcp 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-12-03 56 → 2027-01-02 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `04d51fa13d6e` · [字段定义](../../DATASET.md)*
