# artk0de/TeaRAGs-MCP

⭐ 34 · TypeScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/artk0de/TeaRAGs-MCP) · [官网](https://artk0de.github.io/TeaRAGs-MCP/) · 个人维护

**为 AI 编码代理提供代码库语义索引与图导航的 MCP 服务**

TeaRAGs 是面向 AI 编码代理的本地代码库情报层，通过 MCP 提供五层能力：语义索引、代码图、Git 轨迹、架构检测与词汇分析。代理可从自然语言问题出发定位实现，追踪调用关系与传递影响，并借助修复历史、作者归属等信号辅助复用决策与审查人推荐。默认全本地运行嵌入，云嵌入为可选；首次使用自动下载并启动 Qdrant。以 npm 包分发，提供 Claude Code、Codex、Cursor 等客户端的接入说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义搜索+代码图+Git 历史组合检索，返回结构化 dossier
- 自动安装固定版本 llama.cpp 并管理本地嵌入模型实例池
- 传递影响分析与调用点追踪（trace_path/risk ranking）
- 作者/所有权分析辅助推荐审查人

## 适用场景

- 让编码代理快速找到可复用的实现及其调用方与历史
- 改动前评估某方法变更的影响范围与需验证的入口点
- 大型仓库中按任务描述定位代码而无需先知道符号名
- 为变更自动识别熟悉相关代码的审查人

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7:  Codebase Intelligence layer for AI coding agents
> L8:  Trajectory Enrichment-Aware RAG · served over MCP · local by default
> L66: Connect your agent: setup instructions for Claude Code, Codex,

## 星数曲线

```mermaid
xychart-beta
    title "artk0de/TeaRAGs-MCP 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2027-01-02"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-12-03 33 → 2027-01-02 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `734491e66bc7` · [字段定义](../../DATASET.md)*
