# undevable/context-explorer

⭐ 6 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/undevable/context-explorer) · 个人维护

**为编码 agent 提供单次 MCP 调用按预算返回所需代码片段的本地上下文引擎**

用 Rust 编写的本地代码上下文引擎，以 MCP stdio 服务形式接入 Claude Code、Zed 等编码 agent。一次 explore_codebase 调用返回按任务相关性排序的代码块（full 或 skeleton 形式），打包进 token 预算。索引用 Tree-sitter 分块并构建 BM25S 词法索引、代码图与 Git 共变历史；相关性由决策模型 clef-flash（9B）以概率输出判定，不生成文本，代码一律从磁盘读取。模型不可达时降级为纯检索排序。支持 Linux/macOS（Windows 走 WSL2），许可证为 PolyForm Noncommercial。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次 MCP 调用返回排序代码块，full/skeleton 两种形式并受 token 预算约束
- 决策模型只输出固定选项概率，代码全部从磁盘读取而非模型生成
- BM25S 词法索引 + 代码图 + Git 共变历史，经加权 RRF 融合检索
- 模型慢或不可达时按截止时间返回 degraded 检索结果

## 适用场景

- 让编码 agent 少花轮次和 token 探索仓库
- 在 Claude Code / Zed 等客户端中注册为 MCP 服务器取上下文
- 用 bench/ 套件在自有仓库上评测上下文压缩与检索召回

## 场景标签

`语义搜索` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L13: Local code context engine for coding agents (Claude Code, Zed, `dsh`, ...). Answers *"Given this task, which code i
> L38: agent ──MCP stdio──> cx mcp ──unix socket──> cxd ──HTTP──> decision model (Ollama / Workers AI / SGLang / vLLM)
> L31: ### The model is a decision model, not an LLM

## 星数曲线

```mermaid
xychart-beta
    title "undevable/context-explorer 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-22"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-12 3 → 2026-12-22 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `fba0a0cbce9b` · [字段定义](../../DATASET.md)*
