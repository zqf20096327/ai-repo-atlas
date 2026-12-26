# doITmagic/rag-code-mcp

⭐ 56 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/doITmagic/rag-code-mcp) · [官网](https://doitmagic.github.io/rag-code-mcp/) · 个人维护

**本地语义代码导航 MCP 服务器：为 AI 编码助手提供搜索与调用链**

以 MCP 服务器形式运行的代码索引工具：在本机为项目建 SQLite 索引，向 AI 客户端提供 7 个 rag_ 工具（语义搜索、符号用法、调用层次、包导出、文件上下文、索引管理）。嵌入模型通过自带下载的 llama.cpp 本地运行，无需 Docker、数据库服务器或 API key，凭据类文件不纳入索引。安装器自动配置已检测到的客户端；提供 Linux/macOS/Windows 二进制与源码构建。支持 Go、PHP、Python、JS/TS/Vue、GDScript、HTML 及文档格式。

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

- 7 个 rag_ 工具：搜索、用法、调用层次（4 层）、包导出、文件上下文
- 100% 本地：内置 llama.cpp 嵌入与每项目一个 SQLite 索引文件
- 安装器自动向检测到的 MCP 客户端写入配置，支持 14+ 客户端
- 凭据类文件（.env、*.pem、id_rsa 等）从不被索引

## 适用场景

- 在大型代码库中让 AI 助手回答'谁调用这个方法/哪些类型实现该接口'
- 描述功能语义搜索代码位置，直接定位到符号与行号
- 隐私要求下代码与索引不出本机的团队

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
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-11-27 56 → 2026-12-26 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3e1cc2e04150` · [字段定义](../../DATASET.md)*
