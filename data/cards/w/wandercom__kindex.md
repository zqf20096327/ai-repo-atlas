# wandercom/kindex

⭐ 54 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/wandercom/kindex) · [官网](https://wandercom.github.io/kindex/) · 组织维护

**为 MCP 编码 agent 提供跨工具共享的本地知识图谱记忆索引**

Kindex 以本地 SQLite 知识图谱存储用户与代码库知识，供 Claude Code、Codex、Gemini CLI、Cursor 等 MCP agent 共同读写，实现跨会话/跨厂商的连续性、交接与多 agent 并行协调。图结构为带类型节点、来源标注与衰减的加权图，并按 token 预算控制注入上下文；提供 87 个 MCP 工具与 kin CLI，Dream 后台任务合并重复节点并做 schema 迁移（v12，含快照回滚流程）。Anthropic 抽取与向量检索为可选 extras，数据默认留在本机。BSL 1.1 许可，v0.55.0 为开发预览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 跨 agent 共享的本地知识图谱（~/.kindex/ 与每仓库 .kin/，SQLite 存储）
- 完整 MCP server 暴露 87 个工具（search/learn/context/graph_merge/coord 等）
- 按可用 token 预算管理上下文注入；带 provenance 与 decay 的加权图
- Claude Code 插件一键安装，Codex/Gemini/Antigravity/Muse 提供 setup 命令

## 适用场景

- 多个 AI 编码 agent 之间共享决策与约束，跨会话保持上下文
- 跨厂商交接：新会话自动读取此前沉淀的工程决策
- 在 token 预算内精确控制注入给 agent 的知识量

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: Claude Code, Codex, Gemini CLI, Google Antigravity, OpenCode, Cursor, and other MCP-capable agents each remember fo
> L159: The full MCP server exposes 87 tools, including `search`, `add`, `context`, `show`, `ask`, `learn`, `link`, `edit`

## 星数曲线

```mermaid
xychart-beta
    title "wandercom/kindex 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 52 --> 55
    line [53, 54, 54]
```

2026-12-02 53 → 2026-12-31 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d5b11538a679` · [字段定义](../../DATASET.md)*
