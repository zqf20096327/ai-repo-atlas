# mazulo/leis-mcp

⭐ 95 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/mazulo/leis-mcp) · [官网](https://citalei.app) · 个人维护

**给 AI 助手接入 120 万条巴西法规原文检索的 MCP 服务器**

一个 MCP 服务器，把公共仓库 ctresb/leis 中的 120 万条巴西法律法规接入 Claude Code、Claude Desktop、Cursor、VS Code、Codex 等任意 MCP 客户端。提供按条款号/别名查法条、读取条文原文、全文搜索、分层浏览四类工具；每条响应附带官方来源链接、生效状态、文本版本与废止/否决提示。本地 SQLite 索引约 100 MB，每周更新，缓存内容可离线使用。文本由官方来源自动转换，README 提示可能含 OCR 错误，不替代官方公报。MIT 许可。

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

- 四类 MCP 工具：查法规、读条文、条文内/全库搜索、分层浏览
- 响应附带官方来源链接、生效状态、文本版本与废止/否决自动提示
- 40 余个法规别名（CLT、CDC、LGPD 等）与本地 SQLite 索引，缓存可离线
- 提供 Claude Desktop 扩展包（.mcpb）、Docker 与 HTTP 传输部署方式

## 适用场景

- 在 Claude 中直接引用某法律条文的原文与出处
- 起草或审查文书时核对法条是否已被废止或修改
- 按关键词在 CLT、CDC 等法规中定位相关条款

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L20: **leis-mcp** é um servidor MCP que dá ao Claude Code, ao Claude Desktop, ao Cursor, ao VS Code, ao Codex e a qualqu
> L132: Funciona em qualquer cliente MCP. Todos rodam o mesmo comando, `uvx leis-mcp serve`, depois de um `uvx leis-mcp in
> L264:     server --> index[("Índice SQLite<br>1,2 M normas")]

## 星数曲线

```mermaid
xychart-beta
    title "mazulo/leis-mcp 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 72 --> 97
    line [74, 75, 76, 81, 83, 84, 85, 87, 88, 89, 92, 93, 94, 95, 95]
```

2026-12-04 74 → 2027-01-02 95（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5c1345e38ec0` · [字段定义](../../DATASET.md)*
