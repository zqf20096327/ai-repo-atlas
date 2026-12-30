# roman10899/deepzero

⭐ 5 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/roman10899/deepzero) · 个人维护

**AI agent 零 token 深网搜索 MCP/CLI，本地检索与引用核验**

以本地 CPU ONNX 嵌入加 BM25 路由执行 2-4 跳网页爬取，导航阶段不消耗 LLM token，输出经程序化核验的行内引用（要求与抓取片段子串匹配）。提供 CLI/REPL 与 MCP server 两种形态，可接入 Claude Code/Cursor/Codex 等客户端；内置 SSRF 防护、prompt-injection 过滤、robots.txt 遵循。可选安装 Ollama 用于本地合成，无 Ollama 或 GPU 时自动回退到零 LLM 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 导航零 LLM token：本地 potion-multilingual-128M + MiniLM 打分与 RRF/MMR 排序
- MCP server 接入 AI agent，提供 deep_search 工具与核验引用
- 幻觉防护：每条声明需 25+ 字符子串匹配抓取片段，未核验条目丢弃
- SSRF 防护与 prompt-injection 清洗（隐藏 DOM 文本剥离）

## 适用场景

- 给 Claude Code/Cursor 等 agent 接入零付费 key 的深网搜索
- 低成本获取带可核验引用的搜索结果
- 本地离线运行检索评测（SimpleQA-lite 套件）

## 场景标签

`RAG` `网页抓取` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L9:  DeepZero searches the web, crawls 2–4 hops deep using local CPU embeddings + BM25 (zero LLM tokens for navigation),
> L27: Add `deepzero-mcp` to Claude Code, Cursor, Codex, or Antigravity:
> L36: Exposes **`deep_search(query, seed_url=None, max_depth=3, max_pages=20, mode="web", timeout_sec=45.0)`** returning 

## 星数曲线

```mermaid
xychart-beta
    title "roman10899/deepzero 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-25 4 → 2026-12-30 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `74ba62148b84` · [字段定义](../../DATASET.md)*
