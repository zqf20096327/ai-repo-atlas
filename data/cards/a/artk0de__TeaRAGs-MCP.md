# artk0de/TeaRAGs-MCP

⭐ 34 · TypeScript · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/artk0de/TeaRAGs-MCP) · [官网](https://artk0de.github.io/TeaRAGs-MCP/) · 个人维护

**为 AI 编码代理提供代码库语义索引与图导航的 MCP 服务**

以 MCP 服务器形式向编码代理提供五层索引：语义索引、代码调用图、Git 轨迹、架构检测与命名词汇分析。代理可从自然语言问题出发定位实现，追查调用关系、影响范围、共同变更与作者归属信号，并用 review_changes 检查命名与架构边界。默认全本地运行，嵌入模型经 Ollama 提供，云嵌入为可选项；Qdrant 首次使用时自动下载启动。npm 全局安装，需 Node.js 24+。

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

- 语义检索与代码调用图索引组合：先按含义找代码，再按关系导航
- Git 轨迹信号：提交历史、bug 修复占比、影响范围、作者归属与共同变更检测
- 架构检测与项目词汇分析，输出命名/边界评审结果
- 经 MCP 服务于 Claude Code、Codex、Cursor 等客户端，默认全本地

## 适用场景

- 让编码代理按任务描述直接定位可复用的实现
- 改动前核查调用方与传递性影响范围以制定验证计划
- 评审变更时检查命名是否符合项目既有词汇与架构边界
- 为受影响代码自动推荐熟悉该区域的评审人

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7:  Codebase Intelligence layer for AI coding agents
> L8:  Trajectory Enrichment-Aware RAG · served over MCP · local by default
> L26: changes for review. Fully local by default; cloud embeddings are optional.

## 星数曲线

```mermaid
xychart-beta
    title "artk0de/TeaRAGs-MCP 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-09", "2026-12-19"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-20 33 → 2026-12-19 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fa4fea1135dc` · [字段定义](../../DATASET.md)*
