# 54yyyu/zotero-mcp

⭐ 6,534 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/54yyyu/zotero-mcp) · [官网](https://stevenyuyy.com/zotero-mcp/) · 个人维护

**把 Zotero 文献库接入 Claude/ChatGPT 等 AI 助手的 MCP 服务器**

通过 Model Context Protocol 将用户的 Zotero 研究文献库连接到各类 AI 助手，一个包提供三种使用方式：MCP 服务器（面向无 shell 的聊天客户端）、zotero-cli 配 agent skill（面向有 shell 的编码代理，上下文开销 98 tokens）、Zotero 内置聊天面板插件。支持按标题/作者/标签/全文/语义检索，读取 PDF 元数据与页区间，添加标注高亮，通过 DOI/URL/ISBN/BibTeX 写入条目并管理集合。本地模式直接读取 zotero.sqlite，写入需 Zotero 10+ 本地授权或 Web API key。MIT 与 AGPL 双许可分组件适用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种接入路径：MCP 服务器、CLI+agent skill、Zotero 内插件聊天面板
- 语义搜索支持本地/OpenAI/Gemini/Ollama 嵌入（ChromaDB 可选扩展）
- PDF 精确标注：高亮与区域框定位到具体文字/图/表/公式
- 本地模式直接读取 zotero.sqlite，无需中间服务

## 适用场景

- 在 Claude Desktop 里对话式检索和总结我的 Zotero 文献
- 让 Claude Code/Cursor 等编码代理直接操作文献库
- 在 Zotero 阅读论文时在侧边面板提问并获得带页码引用的回答

## 场景标签

`科研工具` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L22: **Zotero MCP** connects your Zotero research library with ChatGPT, Claude, and other AI assistants (e.g., Cherry St
> L30: One package, `zotero-mcp-server`, ships all three. Pick the one that fits where you work.
> L34: |**For**|Chat apps that speak MCP but have no shell: Claude Desktop, ChatGPT, Cherry Studio, Chorus|Agents with a s

## 星数曲线

```mermaid
xychart-beta
    title "54yyyu/zotero-mcp 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5980 --> 6584
    line [6030, 6039, 6064, 6077, 6094, 6110, 6119, 6136, 6169, 6193, 6230, 6260, 6296, 6336, 6373, 6381, 6395, 6404, 6415, 6438, 6444, 6471, 6484, 6492, 6503, 6516, 6534]
```

2026-11-24 6,030 → 2026-12-23 6,534（+504）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c77b8234be59` · [字段定义](../../DATASET.md)*
