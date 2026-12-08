# Graphify-Labs/graphify

⭐ 158,238 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Graphify-Labs/graphify) · [官网](graphify.com) · 组织维护

**把代码库转成可查询知识图谱的开发者工具，供 AI 编码助手复用上下文**

通过 /graphify 技能接入 Claude Code、Cursor、Codex 等 20+ AI 编码助手，将代码、文档、PDF、图像、视频映射为知识图谱，输出 graph.html、GRAPH_REPORT.md、graph.json 三个文件供查询。代码解析用 tree-sitter AST 本地确定性完成，不调用 LLM、数据不出本机；每条边标注 EXTRACTED/INFERRED 区分来源。提供 explain/query/path 等查询命令，支持约 40 种语言的跨文件调用、导入、继承解析。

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

- tree-sitter AST 本地解析，代码图谱构建零 LLM 调用、数据不出本机
- 每条边带 EXTRACTED/INFERRED 置信标签，区分直接读取与推断
- 支持 explain/query/path 三类查询与 Leiden 社区子系统划分
- 一套安装覆盖 20+ AI 编码助手（macOS/Linux/Windows）

## 适用场景

- 接手陌生项目时让助手解释组件如何连接
- 改动共享组件前追踪其调用方与依赖
- 排查 bug 时查询端点与存储之间的路径
- 让编码 agent 跨会话复用代码库上下文

## 场景标签

`编码 Agent` `知识图谱` `文档解析` · 领域:编码与开发

## 证据(README 行号)

> L29: Type `/graphify` in your AI coding assistant and it maps your entire project (code, docs, PDFs, images, videos) int
> L46: graphify install               # sets up Claude Code (the default)
> L102: |**Cross-file links**|`calls` / `imports` / `inherits` / `mixes_in` resolved across ~40 languages via tree-sitter 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 low · 依据 README sha `1d3ed53f6cc3` · [字段定义](../../DATASET.md)*
