# plur-ai/plur

⭐ 325 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/plur-ai/plur) · [官网](https://plur.ai) · 组织维护

**为 AI agent 提供本地优先共享记忆的 MCP 记忆层**

面向 MCP 客户端的跨工具持久记忆层：agent 的纠正、偏好与约定以纯 YAML engram 存储在本地磁盘，可读取、更正与删除，无需云服务或 API 调用。检索默认 BM25 + 本地 BGE-small 混合，可选 BGE 重排序器提升召回，嵌入器不可用时回退 BM25。通过 npm 安装 CLI 与 MCP server，`plur init` 为 Claude Code、Codex、Cursor、OpenCode 等写入 hooks 与配置实现自动注入；支持 domain/scope 作用域与团队远程存储（PLUR Enterprise）。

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

## 能力要点

- 记忆以纯文本 YAML engram 存于本地磁盘，开放格式可读改删
- 混合检索（BM25+本地 BGE-small），嵌入器不可用时自动回退 BM25
- 为 Claude Code/Codex/Cursor/OpenCode/Antigravity 等 8 类客户端提供 hooks 自动注入
- 按 engram 内容设置 global/project/team 作用域，团队共享走远程存储

## 适用场景

- 让 Claude Code 与 Cursor 等多个 agent 工具共享同一份纠正与偏好记忆
- 团队通过远程存储按 scope 共享项目知识
- 离线/数据主权敏感环境下本地检索 agent 记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: Persistent, **open** memory for AI agents — local-first, zero-cost, shared across MCP tools (Claude Code, Codex, Cu
> L50: PLUR fixes this. Install it once, and corrections, preferences, and conventions persist — across sessions, tools, a
> L87: **Set scope per engram, by content.** Scope is not a once-per-session setting — every `plur_learn` call takes its o

## 星数曲线

```mermaid
xychart-beta
    title "plur-ai/plur 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 307 --> 326
    line [312, 308, 313, 315, 317, 318, 319, 320, 321, 323, 325, 325]
```

2026-11-02 312 → 2026-12-05 325（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `7f214b2ab374` · [字段定义](../../DATASET.md)*
