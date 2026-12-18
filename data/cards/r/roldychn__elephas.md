# roldychn/elephas

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/roldychn/elephas) · [官网](https://roldychn.github.io/elephas/) · 个人维护 · 中文 README

**给 MCP agent 提供本地 SQLite 记忆，压缩后恢复被改掉的决策**

以 MCP 服务器形式运行的本地记忆层：把用户的确切决策原文、来源与被替换的旧决策存入本地 SQLite，在上下文压缩后向 Codex、Claude Code 等客户端提供恢复简报。检索在 CPU 上运行、无需下载模型；提供可选 Blackwell/DGX Spark 后端用于语义搜索与图像。安装支持 PyPI 与 uvx，提供 Codex、Claude Code、Cursor 等客户端的接入命令，并有浏览器演示与基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 决策原文与替换关系存入本地 SQLite，检索在 CPU 运行、无需下载模型
- 恢复简报包含确切引文，审计可发现摘要中被改动的时间与规则
- 支持 checkpoint/resume、revert_memory 等长会话与日志切片恢复工具
- 可选 DGX Spark/Blackwell 后端支持语义搜索与图像

## 适用场景

- agent 会话压缩后恢复之前纠正过的配置决策
- 多客户端共享同一项目记忆笔记本并保留证据引文
- 长期日志会话中按需回取被折叠的历史输出

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: Elephas keeps your exact words, the source and the decision they replaced in local SQLite. It gives Codex, Claude C
> L48: |Codex|`elephas install codex --project . --db .elephas/notebook.sqlite --hooks --guide`|
> L50: |Cursor, Cline, Windsurf, Hermes, Antigravity or a local model with an MCP host|Register command `uvx` with args `[

## 星数曲线

```mermaid
xychart-beta
    title "roldychn/elephas 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `c2256def6595` · [字段定义](../../DATASET.md)*
