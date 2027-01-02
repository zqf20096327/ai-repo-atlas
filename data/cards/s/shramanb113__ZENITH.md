# shramanb113/ZENITH

⭐ 36 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/shramanb113/ZENITH) · [官网](https://shramanb113.github.io/ZENITH/) · 个人维护

**给 AI agent 提供带引用的本地文件混合检索：MCP 服务与多语言库**

以库和单文件形式运行的本地搜索引擎，对代码、文档、PDF 等文件建立索引，查询按关键词、拼写错误、同音与语义匹配，每条结果返回文件、行号与 0-1 的 relevance 分值，并能对无关问题返回 not found。提供三种形态：Node/Python/Go 库、面向 Claude Code/Cursor/Codex 的 MCP 服务器（8 个工具）、以及带索引/搜索/watch 子命令的 CLI。内置 gte-small 嵌入模型，文本不出本机；可选 Ollama 或 OpenAI 兼容 API 嵌入；另提供 Chroma 协议兼容的 HTTP 端点。源码构建需 Go 1.26+ 与 C 编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 关键词+拼写+同音+语义的混合检索，结果带文件行号引用
- MCP 服务器注册到 Claude Code、Cursor、Codex，含 8 个检索管理工具
- 内置 gte-small 嵌入模型，无需服务器与 API key；可选 Ollama/API 嵌入
- 写入先行日志、崩溃测试验证的持久化索引，支持 watch 增量更新

## 适用场景

- 让编码 agent 在仓库及其文档中定位代码并给出文件行号引用
- 构建只依据自家文档回答、答不上就说 not found 的支持/文档机器人
- 在应用内嵌搜索而无需部署搜索服务
- 在本地对个人文档目录做可引用的语义检索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: **Give your AI agent search over your files, with the file and line for every answer.**
> L26: Why it is different: it is a library and a file, not a service. Every query is matched by keyword, typo,
> L79: This registers ZENITH with Claude Code, Cursor and Codex (`--client` picks one). It writes `.mcp.json` and

## 星数曲线

```mermaid
xychart-beta
    title "shramanb113/ZENITH 星数(近 3 点)"
    x-axis ["2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-12-26 35 → 2027-01-02 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `96ba1c6f87c5` · [字段定义](../../DATASET.md)*
