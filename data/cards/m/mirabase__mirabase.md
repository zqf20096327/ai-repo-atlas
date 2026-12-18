# mirabase/mirabase

⭐ 472 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/mirabase/mirabase) · [官网](https://mirabase.io) · 组织维护 · 中文 README

**给 AI agent 提供版本化文件、知识库与长期记忆的统一引擎**

Mirabase 是一个开源引擎，将版本化文件系统、知识索引、长期记忆与 Context Compiler 建在同一数据层上：每次文件改动都是可 diff/回滚的版本，后台由语言模型从文件与对话中抽取带来源引用的记忆，一次检索调用按 token 预算返回带出处的片段与记忆。通过 MCP 或 REST API 供 Claude Code、Codex 等客户端共享同一 Space，各自持有独立权限。README 中的 LoCoMo 评测显示平均输入 token 由 31,299 降至 5,510，准确率由 86.10% 变为 82.92%。限制：不选择默认语言模型，记忆与回答需自行配置 provider key 或 Ollama；starter 栈面向试用，数据库密码固定且为明文 HTTP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件、知识、记忆三层构建于同一版本化数据源，文件变更后记忆后台更新
- Context Compiler 单次调用返回带来源的片段与记忆，受 token 预算约束
- 提供 MCP server、REST API、CLI 及 TypeScript/Python 多框架 SDK 与集成包
- 支持从 Mem0/Zep/Letta 的本地 JSON 文件导入记忆数据

## 适用场景

- 给团队多个 coding agent 提供共享的文件与记忆上下文
- 让 agent 记忆跟随源文件变化保持引用一致
- 在 token 预算内检索带出处的上下文片段
- 自托管部署统一的 agent 记忆服务或使用其托管云

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Mirabase is everything you need to give your agents better context: one open-source engine for versioned files, a 
> L91: **The problem: split systems and drifting context.** Files, search indexes, memory stores, and each agent's notes a
> L106:  Where should Mirabase run? On your machine (Docker) → Local starter: Let Claude Code or Codex set it up for you /

## 星数曲线

```mermaid
xychart-beta
    title "mirabase/mirabase 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 39 --> 511
    line [78, 91, 113, 149, 189, 243, 311, 472]
```

2026-12-10 78 → 2026-12-18 472（+394）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `037aa74387db` · [字段定义](../../DATASET.md)*
