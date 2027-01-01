# austininseoul/psionic-oss

⭐ 3 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/austininseoul/psionic-oss) · [官网](https://psionic.sh) · 个人维护

**为 AI 编码代理提供单文件 SQLite 长期记忆的 MCP 服务器**

以 Rust 实现的记忆引擎与 9 工具 MCP 服务器，将代理的长期记忆存于单个 SQLite WAL 文件：内置 FTS5 BM25、稀有词、子串/trigram、实体图与 int8 向量余弦共 5 路混合检索，可选进程内 ONNX BGE-small 本地嵌入。提供 CLI、自托管 HTTP/stdio MCP 守护进程、TypeScript SDK、Docker 部署，以及托管的 Psionic Cloud 免费层；面向 Claude Code、Codex、Cursor 等编码代理用户。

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

- 单文件 SQLite WAL 存储，5 路混合检索（BM25/稀有词/子串/实体图/向量）
- 9 工具 stdio 与 HTTP/Streamable HTTP MCP 服务器
- 可选本地 ONNX BGE-small 嵌入与纯 Rust int8 量化
- 预编译二进制安装脚本、cargo 源码构建与 docker compose 三种部署路径

## 适用场景

- 给 Claude Code / Codex / Cursor 接入共享长期记忆库
- 本地自托管记忆服务，替代多套向量数据库文件
- 通过云端免费层让多个编码代理连接同一 vault

## 场景标签

`Agent 记忆` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L6: Psionic is a single-file SQLite WAL memory engine (**1.6 ms** local 5-lane hybrid search, **99.20%** LongMemEval-S s
> L29: |**Psionic CLI & Self-Hosted Daemon**|`crates/psionic-cli`|Local single-file SQLite WAL CLI, 9-tool stdio MCP serve

## 星数曲线

```mermaid
xychart-beta
    title "austininseoul/psionic-oss 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ef56c28e8a8e` · [字段定义](../../DATASET.md)*
