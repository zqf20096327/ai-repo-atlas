# wandercom/kindex

⭐ 53 · Python · NOASSERTION · 推送 2026-11-19 · [GitHub](https://github.com/wandercom/kindex) · [官网](https://wandercom.github.io/kindex/) · 组织维护

**给多个 MCP 编码 agent 共享的本地知识图谱记忆**

以本地 SQLite 知识图谱为核心的索引工具：带类型节点、来源追踪与衰减机制，各 agent 可写入决策、约束与项目知识，并按 token 预算控制注入的上下文量。通过 pip/uv 安装，以 MCP 插件或独立 CLI 形式运行，支持 Claude Code、Codex、Gemini CLI、Google Antigravity、OpenCode、Cursor、Muse 等客户端的配置写入。可选 llm extra 提供 Anthropic 驱动的抽取；数据默认全部留在本机。许可为 BSL 1.1，处于开发预览阶段（v0.54.2）。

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

- MCP server 暴露 50+ 原生工具（search/ask/learn/context 等）
- 加权知识图谱：typed nodes、provenance、decay，按 token 预算管理上下文注入
- 为 Claude Code/Codex/Gemini CLI/Antigravity/Muse 提供一键 MCP 与 hooks 配置命令
- 图谱为本地 SQLite（~/.kindex/ 与 per-repo .kin/），默认不出本机

## 适用场景

- 多个编码 agent 之间共享决策、约束与项目记忆
- 跨会话/重启延续工作上下文并在多个 agent 并行时协调
- 为个人与代码库维护可检索的知识图谱索引

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: Claude Code, Codex, Gemini CLI, Google Antigravity, OpenCode, Cursor, and other MCP-capable agents each remember fo
> L97: |`mcp`|`kin-mcp` MCP server (for Claude Code, Codex, Gemini, Antigravity, OpenCode, Cursor, etc.)|
> L159: The MCP server exposes 50+ native tools to supported clients: `search`, `add`, `context`, `show`, `ask`, `learn`, 

## 星数曲线

```mermaid
xychart-beta
    title "wandercom/kindex 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-21", "2026-11-27", "2026-11-30"]
    y-axis "stars" 45 --> 54
    line [47, 48, 49, 46, 49, 50, 51, 52, 53, 53]
```

2026-10-28 47 → 2026-11-30 53（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e33a9c2188ae` · [字段定义](../../DATASET.md)*
