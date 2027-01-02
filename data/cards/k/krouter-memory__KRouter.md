# krouter-memory/KRouter

⭐ 85 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/krouter-memory/KRouter) · [官网](https://krouter-memory.github.io/KRouter/) · 个人维护 · 中文 README

**为个人 AI 工具提供 100% 离线的共享 Markdown+Git 永久记忆层**

KRouter Memory 是一个本地优先的 MCP 服务器与记忆层：把所有记忆以纯 Markdown 文件存储在 Git 仓库中，供 Claude Code、Codex、Cursor、Claude Desktop 等宿主 AI 共享读取。核心机制是本地 KRouter-Gate-2B 1-token 分类门控（约 2.9 GB 模型 + 92 MB LoRA，约 2 GB RAM），每轮注入不超过 160 字符的要点并按需读取文件；默认写入路径不消耗生成式 LLM token。宿主 hook 原生覆盖 Claude Code 与 Codex，Cursor 走会话索引 + MCP，纯 MCP 应用用主动工具访问同一 vault。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 KRouter-Gate-2B 1-token 分类门控：静默、拒答或选页，不生成答案
- 事件驱动被动召回：SessionStart 注入主题索引 + UserPromptSubmit 静默门控（中位约 0.65 s）
- 被替代规则标记 status: superseded 并隐藏正文，历史仍可查询
- 纯 Markdown + Git 存储，Obsidian 可作为可选可视化界面打开同一文件夹

## 适用场景

- 让多个 AI 工具（Claude Code、Codex、Cursor）共享同一份个人长期记忆
- 在离线/无 API key 环境下给 agent 提供规则记忆与拒答门控
- 用 Git 管理可回滚、可版本化的个人知识库

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L9: **KRouter v4.0** is a **100% offline, zero-API-key permanent memory layer** and **shared federated brain** across al
> L5:  by 菲戈传输 · Local-only federated Markdown memory layer &amp; MCP server (Claude Code, Codex, Cursor, OpenCode, Claude

## 星数曲线

```mermaid
xychart-beta
    title "krouter-memory/KRouter 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 82 --> 85
    line [83, 84, 84]
```

2026-12-31 83 → 2027-01-02 84（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `602efc665815` · [字段定义](../../DATASET.md)*
