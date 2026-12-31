# aniketcodes/flowmap-cli

⭐ 13 · Python · MIT · 推送 2026-09-28 · [GitHub](https://github.com/aniketcodes/flowmap-cli) · 个人维护

**面向 LLM 的跨仓库代码语义搜索 CLI**

用 Tree-sitter 做索引、RRF 融合 ripgrep/BM25/向量/符号四路检索，支持跨多仓库、多语言的混合代码搜索，并支持 JSON 输出便于接入 LLM 工具链。增量索引基于 git diff 仅重嵌入改动文件。本地优先：默认通过 Ollama 本地嵌入，数据存于 LanceDB + SQLite，无 API key、无遥测。面向需要理解/检索多仓库代码的开发者与 AI 编码工作流；嵌入也可选 sentence-transformers 后端，Qwen3 重排可由 Ollama 或 in-process transformers 运行。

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

- 4 路混合检索（ripgrep+BM25/FTS+向量+符号），RRF 融合排序
- Tree-sitter AST 索引：提取函数/类/签名，支持 Python、TypeScript、Go、Java、Rust 等
- JSON 输出全命令支持，可管道接入 LLM；git diff 增量重索引
- 本地优先：Ollama 嵌入 + LanceDB/SQLite 存储，无 API key 与遥测

## 适用场景

- 新接手团队时用 flowmap map 快速了解多个代码库结构
- 用自然语言在多个仓库中定位实现某功能的相关函数/类
- 为 LLM/Claude/ChatGPT 提供带 JSON 结构的代码库上下文
- 查看某符号在历史上的 AST 级变更时间线

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: **Cross-repo code intelligence CLI for LLMs.**
> L42: |**Local-first**|Embeddings via Ollama, storage via LanceDB + SQLite — no cloud, no API keys, no telemetry|

## 星数曲线

```mermaid
xychart-beta
    title "aniketcodes/flowmap-cli 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-27", "2026-12-31"]
    y-axis "stars" 10 --> 16
    line [11, 12, 15, 14, 15, 14, 13, 13]
```

2026-12-02 11 → 2026-12-31 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `f71940d6967b` · [字段定义](../../DATASET.md)*
