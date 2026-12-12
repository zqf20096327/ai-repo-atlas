# Bytestay/distill-mcp

⭐ 3 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Bytestay/distill-mcp) · [官网](https://distill.bytestay.pt/integration.html#mcp-server) · 组织维护

**让 AI agent 通过 MCP 获取网页纯净 Markdown 的服务器**

为 MCP 客户端提供两个工具：fetch_markdown 抓取网页并返回去除了导航、广告、脚本后的正文 Markdown（含标题、作者、日期、语言元数据），html_to_markdown 处理已有的 HTML。服务器本地经 stdio 运行，MIT 开源，但实际调用 ByteStay 的付费 Distill API（有免费计划，Basic 每月 15 次），需自备 RapidAPI 或 api.market 的 key。遵守 robots.txt 与 AI opt-out 声明，被拒时返回状态码供 agent 判断；仅支持 HTML，限 5 MB，PDF 被拒。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- fetch_markdown 返回网页正文 Markdown 及标题/作者/日期/语言
- 遵守 robots.txt 与 noai 指令，拒绝时返回结构化 status 与提示
- 支持 Claude Desktop、Cursor、VS Code 等 MCP 客户端的 JSON 配置与 Claude Code 一行接入
- 返回配额余量与错误原因，附处理建议

## 适用场景

- 给 agent 提供去噪后的网页正文用于 RAG
- 对已有的 HTML 片段做正文提取转 Markdown
- 限制免费额度下的小规模网页抓取

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L12: Give your AI agent clean Markdown from any web page: the main content only, without navigation, ads or scripts. Dis
> L29: The server runs locally over stdio with uv. Put your key in its environment.
> L43: claude mcp add distill --env RAPIDAPI_KEY=your-rapidapi-key -- uvx --from bytestay-distill-mcp distill-mcp

## 星数曲线

```mermaid
xychart-beta
    title "Bytestay/distill-mcp 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `faa9b1dcd2ed` · [字段定义](../../DATASET.md)*
