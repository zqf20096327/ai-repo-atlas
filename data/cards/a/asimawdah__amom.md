# asimawdah/amom

⭐ 7 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/asimawdah/amom) · 个人维护

**给 MCP 编码 agent 提供本地共享的项目记忆与代码索引**

Amom 由单个 SQLite 数据库、Python 库、CLI 与 MCP server 组成，为多个 MCP 兼容编码 agent 提供共享的本地项目记忆与代码索引。任务开始时返回决策、教训、符号与带行号的代码片段，结束时保存摘要与决策，供其他 agent 跨会话复用。检索基于 SQLite FTS5 与确定性排序，输出按 token 预算裁剪。不调用模型、无需云账号、无遥测，数据库本地明文存储且不加密。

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

- 一个共享 SQLite 数据库跨 agent、跨会话持久化项目决策与记忆
- SQLite FTS5 混合检索代码块、符号、依赖边与记忆
- 紧凑输出模式：memory_search 载荷比 JSON 小 91%（自述基准）
- amom install 自动检测并配置 18 种编码 agent 的 MCP 条目

## 适用场景

- 多个 AI 编码 agent 之间共享同一项目的决策与经验教训
- 让新会话跳过重新扫描仓库，直接获得代码结构与相关片段
- 控制 agent 的 token 消耗，按预算返回紧凑上下文

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L20: Amom is a single SQLite database, a Python library, a CLI, and an MCP server. It
> L159: Claude Code, OpenAI Codex CLI, Gemini CLI, OpenCode, Cursor, Windsurf, Cline,

## 星数曲线

```mermaid
xychart-beta
    title "asimawdah/amom 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-07"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-06 7 → 2026-12-07 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8b7fd7f6a6d4` · [字段定义](../../DATASET.md)*
