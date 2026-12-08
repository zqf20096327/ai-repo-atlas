# Graphify-Labs/graphify

⭐ 157,787 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Graphify-Labs/graphify) · [官网](graphify.com) · 组织维护

**把代码库构建为可查询知识图谱的 AI 编程助手技能**

Graphify 以 CLI 形式安装后注册为 /graphify 技能，供 Claude Code、Cursor、Codex、Gemini CLI 等 20+ AI 编程助手调用，将代码、文档、SQL schema、配置与 PDF 等映射为知识图谱。代码部分用 tree-sitter AST 本地确定性解析，不调用 LLM；文档与媒体部分可配置调用助手模型或 API key 做语义处理。输出 graph.html、GRAPH_REPORT.md 与 graph.json 三个文件，支持 query/path/explain 查询，每条边标注 EXTRACTED 或 INFERRED 置信标签。跨文件链接解析覆盖约 40 种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.6 天,年发版 100,328 位贡献者
- 涨星:近 1 天 **+566**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- tree-sitter AST 本地解析代码，无 LLM、无向量库、数据不出本机
- 跨 calls/imports/inherits 链接解析覆盖约 40 种语言
- query/path/explain 查询与逐边 EXTRACTED/INFERRED 置信标注
- 一次安装适配 Claude Code、Cursor、Codex 等 20+ 助手平台

## 适用场景

- 接手陌生项目时让助手解释主要组件如何连接
- 排查 bug 时追踪端点与存储之间的调用路径
- 给编码 agent 提供跨会话可复用的代码库上下文

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L29: Type `/graphify` in your AI coding assistant and it maps your entire project (code, docs, PDFs, images, videos) int
> L31: - **Code maps for free, fully local.** Code is parsed with tree-sitter AST: deterministic, no LLM, nothing leaves y
> L189: Then run `graphify install` once. It detects which assistant you run and registers the skill, so there is no per-a

## 星数曲线

```mermaid
xychart-beta
    title "Graphify-Labs/graphify 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 143046 --> 159127
    line [144386, 145594, 146103, 146695, 147237, 147675, 148314, 149036, 149622, 150136, 150601, 151141, 151572, 151994, 152546, 153363, 153837, 154259, 154568, 154961, 155511, 156106, 156586, 157089, 157412, 157787, 157787]
```

2026-11-08 144,386 → 2026-12-08 157,787（+13,401）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `663b7ac813a9` · [字段定义](../../DATASET.md)*
