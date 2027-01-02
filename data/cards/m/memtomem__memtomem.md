# memtomem/memtomem

⭐ 27 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/memtomem/memtomem) · [官网](https://memtomem.com/ltm/) · 组织维护

**给 AI 编码代理提供本地 Markdown 长期记忆，跨工具共享**

以 MCP 服务器与 CLI 形式运行的记忆层：把会话中完成的工作、决策与后续步骤以 Markdown 文件保存到本地，供 Claude Code、Codex CLI、Cursor 等编码代理跨会话续接；续接前会与 Git 仓库比对。默认 hook-free、BM25 关键词检索，启用嵌入后支持关键词+语义混合检索，支持 handoff 保存/恢复、brief、harvest 等命令。默认不将笔记文本发送外部服务；配置云端模型时例外。安装需 Python 3.12（uv 自动获取），不支持 Alpine Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Markdown 本地存储，可用常规工具读取、编辑与版本管理
- BM25 关键词 + ONNX 嵌入语义的混合检索，多语言预设（含韩文优化）
- 一个记忆存储跨 Claude Code、Codex CLI、Cursor、OpenCode 等多个代理共享
- handoff save/resume 工作流，续接时与 Git 仓库比对

## 适用场景

- 在一个编码代理结束会话后，换另一个代理续接同一任务
- 为个人或项目维护可检索的长期记忆库
- 在不联网发送笔记文本的前提下本地检索开发笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: > Stop in one coding agent and pick the work up in another. memtomem saves what was done, what was decided, and what
> L45: - It connects each agent it finds: Claude Code, Codex CLI, Cursor, Antigravity CLI, OpenCode, Kimi Code, Hermes Age

## 星数曲线

```mermaid
xychart-beta
    title "memtomem/memtomem 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-12-03 26 → 2027-01-02 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `380bc541e1b8` · [字段定义](../../DATASET.md)*
