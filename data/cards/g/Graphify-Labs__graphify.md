# Graphify-Labs/graphify

⭐ 154,568 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/Graphify-Labs/graphify) · [官网](graphify.com) · 组织维护

**把代码库映射成可查询知识图谱，供 AI 编码助手跨会话复用**

以 CLI 与助手技能形式提供的代码库知识图谱工具：用 tree-sitter 对约 40 种语言做确定性 AST 解析，解析过程本地运行、不调用 LLM；文档、PDF、图片、音视频的语义处理可选调用已配置的助手模型或 API key。每条边标注 EXTRACTED（源码显式）或 INFERRED（解析推断），输出 graph.html、GRAPH_REPORT.md 与可查询的 graph.json。支持 explain/query/path 三类查询，一条安装命令可注册到 20+ AI 编码助手，跨 macOS/Linux/Windows。持续在线、跨仓库与 Sentry/Jira 连接器属于其云端服务能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.6 天,年发版 100,328 位贡献者
- 涨星:近 1 天 **+566**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- tree-sitter AST 本地确定性解析，图谱构建阶段 0 LLM 调用
- 每条边带 EXTRACTED/INFERRED 置信标签，路径查询返回最弱跳置信度
- 跨约 40 种语言解析 calls/imports/inherits，图之外还纳入文档、PDF、图片与音视频
- 一条 graphify install 注册到 20+ AI 编码助手（含项目级 --project 安装）

## 适用场景

- 接手陌生项目时让助手解释各组件如何连接
- 改动共享组件前追踪其调用者与依赖
- 排查 bug 时查询端点与存储之间的调用路径
- 让编码助手跨会话复用同一份代码库图谱上下文

## 场景标签

`知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L29: Type `/graphify` in your AI coding assistant and it maps your entire project (code, docs, PDFs, images, videos) int
> L31: - **Code maps for free, fully local.** Code is parsed with tree-sitter AST: deterministic, no LLM, nothing leaves y
> L189: Then run `graphify install` once. It detects which assistant you run and registers the skill, so there is no per-a

## 星数曲线

```mermaid
xychart-beta
    title "Graphify-Labs/graphify 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 132253 --> 156596
    line [136009, 136845, 137681, 138548, 139359, 139926, 140446, 134281, 144386, 145594, 146103, 146695, 147237, 147675, 148314, 149036, 149622, 150136, 150601, 151141, 151572, 151994, 152546, 153363, 153837, 154259, 154568]
```

2026-10-27 136,009 → 2026-11-29 154,568（+18,559）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `bd442caa2670` · [字段定义](../../DATASET.md)*
