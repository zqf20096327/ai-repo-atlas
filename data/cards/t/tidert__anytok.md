# tidert/anytok

⭐ 3 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/tidert/anytok) · 个人维护

**给 LLM/RAG 开发者的本地预检 token 计数器与上下文成本分析工具**

以 Rust 编写的单二进制 token 计数与上下文分析工具，全部计算在本地完成，无网络调用。内嵌 49 套官方 BPE/SentencePiece/WordPiece/Unigram 词表与 809 个模型规格，支持 OpenAI/Anthropic/Gemini 请求的逐组成部分 token 分解（X-Ray）、多模型成本矩阵对比、代码仓库上下文占用审计，以及满足 max_input_tokens/max_cost_usd 约束的 AST 安全裁剪。提供 Python、Node.js/Bun、Go SDK 与内置 MCP 服务器；对闭源服务端 tokenizer（Claude/Gemini/Nova/Grok）明确标记为本地近似而非精确结果。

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

- 单二进制内嵌词表与模型规格，零下载、可离线运行
- 对请求做 Instructions/Tools/消息/图像等分项 token 占比分解（xray）
- 一次载荷对 20 个旗舰或全部 809 个模型生成成本矩阵（compare）
- 提供 Python/Node.js/Go SDK 与 MCP 服务器（count/xray/compare/audit/fit）

## 适用场景

- 发送请求前预估多模型 token 数与费用
- 分析 agent 会话中 MCP 工具 schema 的上下文占用
- 裁剪超长 payload 以满足输入 token 或成本上限
- 在离线/隔离服务器上运行 token 计数

## 场景标签

 · 领域:LLM 基础设施/开发者工具

## 证据(README 行号)

> L10: **Ultra-fast, 100% local, zero-latency pre-flight LLM & RAG token counter, multimodal context X-Ray, 809-model cost
> L19: 3. **Zero-DOM Prompt X-Ray (`anytok xray` / `XrayFast` / `XrayParts` — `3.1 µs`, `0 allocs/op`) & Nanosecond 1M-Tok
> L24: 8. **Built-in Model Context Protocol Server (`anytok mcp`)** — Zero-dependency JSON-RPC 2.0 `stdio` MCP server expo

## 星数曲线

```mermaid
xychart-beta
    title "tidert/anytok 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0ec415bfc3b9` · [字段定义](../../DATASET.md)*
