# Cognilogical/NeuroStrata

⭐ 15 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Cognilogical/NeuroStrata) · 个人维护

**给 AI 编码代理提供持久记忆、任务与工作流管理的 MCP 服务器**

以单一 Rust 二进制实现的 MCP 服务器，为编码代理提供六类能力：三检索面记忆（LadybugDB HNSW 向量、Tantivy 全文、自研 BM25）、六语言 Tree-sitter AST 软件图、W3C RDF/SPARQL/SHACL 语义层、带三重软锁的任务执行生命周期（快照强制、done 前知识提取、pre-push git 门禁）、子代理上下文自动注入，以及数字孪生与 rootless podman 沙箱预检。面向使用 OpenCode、Claude Code、Codex CLI 等编码代理的开发者，通过 scripts/build.sh 构建后由代理一句指令完成项目初始化。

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

- 三检索面记忆：HNSW 向量、Tantivy 全文、自研 BM25，互不融合
- 六语言 AST 图与 SPARQL 1.1 精确查询，编辑前查询影响半径
- 三重软锁任务门禁：含 pre-push 阻塞未完成任务
- 为 OpenCode/Claude Code/Hermes/Codex CLI 等自动安装并注入子代理上下文插件

## 适用场景

- 让编码代理跨会话记住规则、失败尝试与架构约束
- 在编辑代码前查询调用图与上下游影响范围
- 用 git push 门禁强制任务收尾并沉淀经验
- 多代理协作时自动向子代理传递任务上下文

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: Through **one unified MCP interface**, NeuroStrata gives your coding agents **six distinct ways to think, remember,
> L104: # 1. Build and install the single Rust binary (includes embedded LadybugDB + Tantivy + FastEmbed ONNX)
> L120: 2. Auto-detects your active CLI/terminal harness (**OpenCode**, **Claude Code**, **Hermes**, **Codex CLI**, **GitH

## 星数曲线

```mermaid
xychart-beta
    title "Cognilogical/NeuroStrata 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-20", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 16
    line [10, 11, 12, 14, 15, 15]
```

2026-12-04 10 → 2027-01-02 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `72f361756051` · [字段定义](../../DATASET.md)*
