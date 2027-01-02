# Graphify-Labs/graphify

⭐ 167,535 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Graphify-Labs/graphify) · [官网](graphify.com) · 组织维护

**把代码库与文档建成可查询知识图谱的编码助手技能**

以 CLI 加 /graphify 技能形式接入 20+ AI 编码助手：用 tree-sitter AST 本地确定性解析代码（跨约 40 语言解析 calls/imports/inherits 等跨文件链接），并结合文档、SQL schema、PDF、图片等构建知识图谱，输出 graph.html/GRAPH_REPORT.md/graph.json 三个文件供查询。每条边标注 EXTRACTED 或 INFERRED 置信标签；支持 explain/query/path 命令；代码部分不调用 LLM，文档与媒体的语义处理需配置模型后端。提供 LOCOMO 等基准数据及 BENCHMARKS.md 复现说明。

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

- tree-sitter AST 本地确定性解析，代码阶段无 LLM、数据不出本机
- 每条边带 EXTRACTED/INFERRED 置信标签，可追溯来源
- 支持 20+ 编码助手平台（Claude Code/Cursor/Codex/Gemini CLI 等）
- 不依赖向量库/embedding，以图遍历方式查询

## 适用场景

- 加入陌生项目时让助手解释组件间连接关系
- 追踪某个共享组件的调用者与依赖路径
- 调查 bug 时查询端点到存储之间的调用链

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L29: Type `/graphify` in your AI coding assistant and it maps your entire project (code, docs, PDFs, images, videos) int
> L31: - **Code maps for free, fully local.** Code is parsed with tree-sitter AST: deterministic, no LLM, nothing leaves y
> L46: graphify install               # sets up Claude Code (the default)

## 星数曲线

```mermaid
xychart-beta
    title "Graphify-Labs/graphify 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 155492 --> 168629
    line [156586, 157089, 157412, 157787, 158238, 159174, 159627, 160003, 160332, 160671, 161172, 161486, 162084, 162414, 162734, 163133, 163591, 163959, 164333, 164647, 164921, 165201, 165530, 166432, 167114, 167535, 167535]
```

2026-12-04 156,586 → 2027-01-02 167,535（+10,949）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `7093a6edf97d` · [字段定义](../../DATASET.md)*
