# sametbrr/llm-wiki-manager

⭐ 74 · Python · MIT · 推送 2026-11-02 · [GitHub](https://github.com/sametbrr/llm-wiki-manager) · 个人维护

**给 Claude Code/Codex 用的技能插件：让 LLM 维护持久化 markdown wiki**

一个面向 Claude Code 与 Codex 的 Agent Skill 插件，实现 Karpathy 提出的 LLM Wiki 模式：LLM 负责读取原始来源、撰写摘要页、维护交叉引用与索引日志，用户负责策展来源与提问。包含 9 种操作模式（bootstrap/ingest/query/update/lint 等）、5 个仅用 Python 标准库的幂等脚本、8 个页面模板和 11 篇参考文档。要求 Python 3.9+，无需 pip 安装依赖，支持多 wiki 路由与 Obsidian 格式链接检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 种操作模式：bootstrap、ingest、query、update、lint、schema-evolve、multi-wiki、migrate、teach
- 5 个 Python stdlib 幂等脚本，无第三方依赖，Python 3.9+ 即可
- 每条论断可溯源到 raw/ 原始来源，矛盾用 warning callout 标记而非覆盖
- 支持项目 wiki 与全局 wiki 间的四类路由场景，兼容 Obsidian 库

## 适用场景

- 把 PDF/文献持续归档到个人知识库并自动建立交叉引用
- 对已编译的 wiki 提问并获得带引用的回答
- 新来源推翻旧论断时在多个页面间传播更新
- 对知识库做健康检查，检测孤儿页、断链与索引漂移

## 场景标签

`知识库管理` `科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L9: An Agent Skill and plugin for Claude Code and Codex for building and maintaining a personal LLM-managed wiki — a per
> L43: - Claude Code, OpenAI Codex, or any agentskills.io-compatible agent
> L29: Instead of RAG — where the LLM rediscovers answers from raw documents on every query — this pattern has the LLM **c

## 星数曲线

```mermaid
xychart-beta
    title "sametbrr/llm-wiki-manager 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-26", "2026-11-30"]
    y-axis "stars" 70 --> 75
    line [71, 72, 71, 72, 73, 74, 74]
```

2026-10-28 71 → 2026-11-30 74（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `9f296bc99bd0` · [字段定义](../../DATASET.md)*
