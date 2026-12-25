# artk0de/TeaRAGs-MCP

⭐ 34 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/artk0de/TeaRAGs-MCP) · [官网](https://artk0de.github.io/TeaRAGs-MCP/) · 个人维护

**为 AI 编码 agent 提供代码库语义索引与图导航的 MCP 服务**

TeaRAGs 以 MCP 接口向编码 agent 提供代码库情报层：语义索引按任务描述定位实现，代码图追踪调用关系与传递影响，Git 历史提供修复占比、共变与所有权信号，另有架构检测器与项目词汇分析。默认全本地运行，Qdrant 首次使用自动下载启动，云嵌入为可选项。经 npm 全局安装，需 Node.js 24+ 与 Ollama 拉取本地代码嵌入模型。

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

- 语义索引 + 代码图 + Git 轨迹五层能力，统一 MCP 接口
- 默认全本地运行，云嵌入可选，Qdrant 自动下载启动
- 传递影响分析、共变检测、reviewer 候选识别等仓库情报工具
- 提供 Claude Code、Codex、Cursor 等 MCP 客户端的接入说明

## 适用场景

- 让编码 agent 按自然语言找到可复用的实现及其调用方
- 改代码前评估影响的传递范围并生成验证计划
- 自动识别熟悉相关代码的 reviewer 候选
- 检测代码库中的结构性问题与命名不一致

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7:  Codebase Intelligence layer for AI coding agents
> L23: **🔬 TeaRAGs is a microscope for your codebase.** It gives coding agents
> L40: Connect your agent: setup instructions for Claude Code, Codex,

## 星数曲线

```mermaid
xychart-beta
    title "artk0de/TeaRAGs-MCP 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-25"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-26 33 → 2026-12-25 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b9e195bd3bfc` · [字段定义](../../DATASET.md)*
