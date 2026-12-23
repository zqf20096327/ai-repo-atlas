# Cognilogical/NeuroStrata

⭐ 14 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Cognilogical/NeuroStrata) · 个人维护

**为 AI 编码代理提供统一记忆、任务与工作流的 MCP 系统**

以单个 Rust 二进制与一个 MCP 接口运行的代理认知层：嵌入 LadybugDB 向量与属性图数据库、六语言 Tree-sitter AST 图、W3C RDF/SPARQL/SHACL 语义层、三种确定性检索面（HNSW 向量/Tantivy 全文/自研 BM25）、数字孪生状态版本化与二进制任务门禁。自动安装各 CLI 工具的插件与 git hooks，向子代理注入上下文，用 pre-push 任务门禁阻止未完成工作。安装需经 scripts/build.sh 编译，podman 沙箱为可选安全功能。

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

- 一个 MCP 接口提供六类思考能力：记忆、结构、语义、执行、子代理、沙箱
- 三种检索面（HNSW 向量、Tantivy 全文、自研 BM25）+ 1-2 跳图扩展
- 三重软锁：零动作启动、完成强制记忆提取、pre-push 任务门禁
- 为 OpenCode/Claude Code/Hermes/Codex CLI/Copilot CLI/OpenClaw 自动装插件

## 适用场景

- 让编码代理跨会话记住规则、失败尝试与架构约束
- 编辑前查询调用图与影响范围，避免破坏远端调用方
- 用 git push 门禁阻止半成品任务被合入
- 向子代理自动注入目标、规则与 AST 上下文

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: Through **one unified MCP interface**, NeuroStrata gives your coding agents **six distinct ways to think, remember,
> L93: # 1. Build and install the single Rust binary (includes embedded LadybugDB + Tantivy + FastEmbed ONNX)
> L58: - **Zero-Dependency Harness Interception:** Embedded plugins for **OpenCode**, **Claude Code**, **Hermes Agent**, *

## 星数曲线

```mermaid
xychart-beta
    title "Cognilogical/NeuroStrata 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 14, 14]
```

2026-12-04 10 → 2026-12-23 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `2da4fd0ff82e` · [字段定义](../../DATASET.md)*
