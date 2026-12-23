# zoharbabin/web-researcher-mcp

⭐ 108 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/zoharbabin/web-researcher-mcp) · [官网](https://zoharbabin.com/web-researcher-mcp/) · 个人维护

**给 Claude/Cursor 等 MCP 客户端提供联网检索与引文核查的本地服务器**

以 MCP 服务器形式运行在本机的网络研究工具：提供 37 个工具，覆盖网页与学术检索、SEC 文件/法庭记录/专利/临床试验等一手来源搜索、整页读取（PDF、Word、YouTube 字幕）、引文逐条核查与参考文献审计、多步深度研究与跨会话保存。默认走 DuckDuckGo 免 API key，可选配置其他搜索提供商。分发为签名二进制，经 uvx/brew/安装脚本/PyPI 安装，另有 Python SDK。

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

- verify_citation / audit_bibliography 检查来源是否存在、是否被撤稿、链接是否有效
- 37 个工具覆盖搜索、整页抓取、专利/SEC/法律/临床试验检索
- 默认 DuckDuckGo 搜索无需 API key，多搜索引擎互为备份
- 会话跨上下文丢失保存，引文可导出 APA/MLA/BibTeX/RIS/CSL-JSON

## 适用场景

- 为法庭文书、出版物、客户报告核查每条引文的真实性
- 让 AI 助手搜索 SEC 文件、专利、判例等一手资料
- 审计 AI 生成的参考文献列表，标记撤稿与死链
- 跨对话保存研究进度并导出带出处的报告

## 场景标签

`网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L22:  web-researcher-mcp MCP server
> L110: Works with Claude, Claude Desktop, Cursor, VS Code, Codex, Gemini CLI, and any AI assistant that supports MCP.
> L137: 37 tools organized by outcome — catch fake citations, cross-check models, track topics over time, search filings a

## 星数曲线

```mermaid
xychart-beta
    title "zoharbabin/web-researcher-mcp 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 76 --> 112
    line [79, 81, 99, 101, 102, 106, 107, 108, 109, 108, 108]
```

2026-11-24 79 → 2026-12-23 108（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `da1c59af8983` · [字段定义](../../DATASET.md)*
