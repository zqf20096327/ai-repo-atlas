# cyberlife-coder/VelesDB

⭐ 107 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/cyberlife-coder/VelesDB) · [官网](https://velesdb.com) · 组织维护

**AI agent 的本地优先可解释记忆引擎，向量+图+列存合一**

单二进制数据库，在 VelesQL 下融合向量（HNSW+SIMD）、图与列存三种引擎；为 agent 提供持久记忆层，write path 无模型调用，数据不出本机。why() 通过图链接返回每条 recall 的证据路径；上下文编译器在超预算时按规则压缩并逐片段记录决策。提供 Python/Node/MCP/REST/WASM 多形态，安装向导可为 Claude Code、Codex、Cursor、Windsurf 等 harness 配置 hooks 与共享 daemon。默认 hash 嵌入器是词法匹配，语义 recall 需接本地 Ollama 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制融合向量+图+列存，一条语句跨三引擎
- why() 返回每条 recall 的证据路径，压缩决策带规则 id 与风险等级
- 本地优先：无云、无 API key，内存路径无 LLM 调用
- 提供 Python/Node/MCP/REST/WASM/桌面/浏览器多运行形态

## 适用场景

- 给 agent 配置跨会话持久且可审计的记忆
- 本地/离线环境下做语义召回与事实图谱检索
- 在 token 预算内确定性压缩工具结果与上下文
- 为多个 MCP 客户端共享同一份本地记忆

## 场景标签

`向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One ~14 MB binary fuses vector + graph + columnar under a single query language — with an agent memory that shows i
> L52: The wizard detects your platform (macOS / Linux / Windows) and which harnesses are installed (Claude Code, Codex, C
> L84: - **One database instead of three.** Vectors for *"what feels similar"*, a graph for *"what is connected"*, typed c

## 星数曲线

```mermaid
xychart-beta
    title "cyberlife-coder/VelesDB 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 104 --> 108
    line [105, 106, 105, 106, 107, 107]
```

2026-11-27 105 → 2026-12-26 107（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b07ac2f6c40e` · [字段定义](../../DATASET.md)*
