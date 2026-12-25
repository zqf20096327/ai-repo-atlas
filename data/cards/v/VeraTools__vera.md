# VeraTools/vera

⭐ 167 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/VeraTools/vera) · 组织维护

**给 AI 编码代理与开发者的本地代码检索 CLI：省上下文定位代码**

面向 AI 编码代理与终端开发者的代码检索与结构导航工具：以 BM25 关键词搜索加向量相似度并行检索，融合排序后可选接 cross-encoder 重排，输出带文件路径、行范围与符号标识的 Markdown 代码块。以 Rust 编写的单一原生二进制分发，索引存于项目内 `.vera/`，无后台守护进程或数据库服务。嵌入默认在本机 CPU 上离线运行，也可指向 OpenAI 兼容 API。支持 tree-sitter 解析 65 种语言中的符号级分块，并提供 MCP server 与 agent skill 两种接入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25 与向量相似度混合检索，融合后可选 cross-encoder 重排
- tree-sitter 符号级 AST 分块，支持 65 种语言中的 54 种符号提取
- 结构化查询：definitions/references/routes/env/sql/impls 一调用完成
- MCP server（stdio、7 个工具）与跨代理 skill 两种集成方式

## 适用场景

- 让编码代理在陌生仓库中直接定位相关符号，减少上下文消耗
- 在终端中按自然语言或符号名搜索函数定义与调用点
- 重构前枚举某符号的调用者或被调函数
- 离线/内网环境下对代码库与依赖缓存建立本地索引检索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L12: **Code retrieval and structural navigation for AI coding agents, built to spend less context finding the right code
> L18: Coding agents burn context fast in unfamiliar repositories: running broad text searches, opening half-related files
> L80: Use `vera mcp` when your client is built around MCP tools, runs without general shell access, or shares a team serv

## 星数曲线

```mermaid
xychart-beta
    title "VeraTools/vera 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 149 --> 168
    line [150, 151, 152, 153, 154, 155, 156, 158, 163, 165, 166, 167, 167]
```

2026-11-18 150 → 2026-12-25 167（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `98ab201bcad1` · [字段定义](../../DATASET.md)*
