# cyberlife-coder/VelesDB

⭐ 105 · Rust · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/cyberlife-coder/VelesDB) · [官网](https://velesdb.com) · 个人维护

**本地优先的 AI agent 可解释记忆引擎数据库**

单二进制融合向量、图与列式三种引擎，用统一查询语言 VelesQL 访问；why() 通过图链接返回每条召回背后的证据路径，压缩决策带规则 id、原因与风险级别。写入路径无模型调用，默认离线 hash 嵌入器为词法匹配，可选 Ollama 等本地嵌入模型做语义召回。记忆路径无云、无 API key，数据不出本机。提供 Python/Node SDK、MCP 服务器、REST 接口、WASM 浏览器构建与 Docker 镜像，面向为 AI agent 提供持久记忆的开发者。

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

- 向量+图+列式三引擎单二进制，统一 VelesQL 查询
- why() 返回每条召回的证据路径，含无共同词汇的关联事实
- 本地优先：无云、无 API key，记忆路径无 LLM 调用
- 确定性上下文编译器按 token 预算压缩并记录逐片段决策

## 适用场景

- 给 AI agent 加可审计的跨会话持久记忆
- 在离线/隔离环境中本地运行 agent 记忆库
- 压缩超长工具结果与上下文以降低 token 开销
- 用一条查询同时做语义相似、图关系与列过滤

## 场景标签

`Agent 记忆` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One ~14 MB binary fuses vector + graph + columnar under a single query language — with an agent memory that shows i
> L74: **Memory used *continuously*, not just available:** `integrations/agent-hooks/` wires six Claude Code hooks — `Sess
> L66: claude mcp add velesdb-memory -- ~/.cargo/bin/velesdb-memory    # any MCP client works

## 星数曲线

```mermaid
xychart-beta
    title "cyberlife-coder/VelesDB 星数(近 9 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-15", "2026-11-19", "2026-11-20", "2026-12-02"]
    y-axis "stars" 99 --> 107
    line [100, 101, 100, 102, 104, 105, 106, 105, 105]
```

2026-10-30 100 → 2026-12-02 105（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f83c8d3b45ab` · [字段定义](../../DATASET.md)*
