# zoharbabin/web-researcher-mcp

⭐ 79 · Go · MIT · 推送 2026-11-28 · [GitHub](https://github.com/zoharbabin/web-researcher-mcp) · [官网](https://zoharbabin.com/web-researcher-mcp/) · 个人维护

**本机运行的 MCP 服务器：联网检索并核验 AI 引用的每个来源**

以 MCP 服务器形式运行的网页研究工具：提供 37 个工具覆盖网页/学术/专利/SEC 文件/法院记录/临床试验等检索、整页读取（含 PDF、Word、YouTube 字幕）以及引用核验（verify_citation、audit_bibliography、verify_recommendation）。默认用 DuckDuckGo 搜索无需 API key，登录状态经加密存储且可随时清除。面向需要引用可追溯的研究、法律、新闻等用户，通过 uvx/brew/安装脚本等方式本机部署，供 Claude、Cursor 等任何 MCP 客户端调用，另有 Python SDK 与 Colab 示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 37 个 MCP 工具覆盖检索、整页读取与引用核验
- verify_citation/audit_bibliography 返回证据而非判定，含撤稿与死链检查
- 默认 DuckDuckGo 搜索无需 API key，多引擎互为备份
- 可选审计日志以防篡改哈希链记录每次工具调用，发布带签名与 SLSA 溯源

## 适用场景

- 核验论文或报告参考文献是否存在、被撤稿或链接失效
- 搜索 SEC 文件、法院判例、专利与临床试验等一手来源
- 让 AI 读取登录后可见的整页内容（如 LinkedIn、X）
- 跨会话保留研究记录并导出 APA/BibTeX 等格式引文

## 场景标签

`网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L22:  web-researcher-mcp MCP server
> L110: Works with Claude, Claude Desktop, Cursor, VS Code, Codex, Gemini CLI, and any AI assistant that supports MCP.
> L137: 37 tools organized by outcome — catch fake citations, cross-check models, track topics over time, search filings a

## 星数曲线

```mermaid
xychart-beta
    title "zoharbabin/web-researcher-mcp 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-16", "2026-11-29"]
    y-axis "stars" 69 --> 80
    line [71, 72, 74, 75, 70, 77, 78, 79, 79]
```

2026-10-27 71 → 2026-11-29 79（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `8005adda4ac4` · [字段定义](../../DATASET.md)*
