# LameGz/Obsidian-Base-Builder

⭐ 13 · Python · 推送 2026-12-12 · [GitHub](https://github.com/LameGz/Obsidian-Base-Builder) · [官网](https://github.com/LameGz/Obsidian-Base-Builder/releases/latest) · 个人维护 · 中文 README

**把 Obsidian 变成中文 PARA 知识库与 AI 会话记忆库的 CLI 工具**

一个 Python CLI（obb），一条命令为 Obsidian 搭建中文 PARA 目录、模板与原生 Bases 看板；核心机制是把 Claude Code/Codex 等 AI 会话经 ingest 归档、distill 提炼候选、人工 review 后 promote 写入稳定笔记，再用 BM25 做本地 recall 检索，处理新旧决定的替代与冲突提示。运行时只用 Python 标准库，零第三方依赖；检索是确定性本地 BM25 而非 LLM 调用。需要 Python 3.10+、Git 与支持 Bases 的 Obsidian。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ingest→distill→review→promote→recall 的会话记忆闭环，含 --supersedes 修订链
- 本地 BM25 中英文检索，支持 --canonical-only/--include-sessions 等范围控制
- 一键导出 claude/codex/cursor/opencode 等宿主的集成配置与 Hook
- 运行时只用 Python 标准库，80 项自动化测试

## 适用场景

- 把和 AI 助手确认过的决定沉淀到 Obsidian，下次会话可检索
- 在 Claude Code 与 Codex 等工具间共享同一份决定记忆
- 用 Obsidian 管理中文 PARA 笔记与复核看板

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L8:  Obsidian Base Builder（obb）帮你搭好中文知识库，把 AI 会话里确认过的决定留给下次用。
> L32:  会话经 ingest 归档、distill 提炼、人工复核后用 promote 写入知识库，再用 recall 检索。已有笔记可以直接参与检索。
> L40: |带到下次对话|`recall`|本地用 BM25 检索中英文笔记，返回相关片段和可用的来源链接。加 `--json` 方便脚本或智能体读取。|

## 星数曲线

```mermaid
xychart-beta
    title "LameGz/Obsidian-Base-Builder 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-05 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6d68dd371d91` · [字段定义](../../DATASET.md)*
