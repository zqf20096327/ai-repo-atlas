# Graphify-Labs/graphify

⭐ 164,921 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Graphify-Labs/graphify) · [官网](graphify.com) · 组织维护

**给 AI 编码助手把代码库映射成可查询知识图谱的技能**

Graphify 以 CLI 加助手技能的形式运行：在 Claude Code、Cursor 等 20+ 编码助手中输入 /graphify，将代码库连同文档、SQL schema、PDF、图片视频映射为知识图谱，输出 graph.html（可视化）、GRAPH_REPORT.md 与 graph.json（可查询）。代码解析用 tree-sitter AST，确定性且本地完成、不调用 LLM；文档与媒体走可配置的语义后端。每条边标注 EXTRACTED/INFERRED 及置信度。支持 explain/query/path 三类查询。PyPI 包名为 graphifyy（双 y），官方声明其他 graphify* 包与其无关。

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

- tree-sitter AST 本地确定性解析，代码图谱构建不调用 LLM
- 每条边带 EXTRACTED/INFERRED 标签与整体置信度（取最弱跳）
- 跨约 40 种语言解析 calls/imports/inherits/mixes_in
- 一个安装命令注册到 20+ 编码助手（macOS/Linux/Windows）

## 适用场景

- 加入陌生项目时让助手解释各组件如何连接
- 追踪某个共享组件的调用者与依赖路径
- 把设计注释（NOTE/WHY）与 ADR/RFC 关联到代码节点
- 排查 bug 时查询端点到存储之间的路径

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L25:  Turn your codebase into a queryable knowledge graph. Trace dependencies, understand how components connect, and gi
> L29: Type `/graphify` in your AI coding assistant and it maps your entire project (code, docs, PDFs, images, videos) int
> L77: **One install, any assistant, any OS.** Claude Code, Cursor, Codex, Gemini CLI, GitHub Copilot, and 20+ more, on ma

## 星数曲线

```mermaid
xychart-beta
    title "Graphify-Labs/graphify 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 152729 --> 166029
    line [153837, 154259, 154568, 154961, 155511, 156106, 156586, 157089, 157412, 157787, 158238, 159174, 159627, 160003, 160332, 160671, 161172, 161486, 162084, 162414, 162734, 163133, 163591, 163959, 164333, 164647, 164921]
```

2026-11-27 153,837 → 2026-12-26 164,921（+11,084）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `cc6e1a1bff2a` · [字段定义](../../DATASET.md)*
