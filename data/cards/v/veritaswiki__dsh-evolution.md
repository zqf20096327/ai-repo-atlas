# veritaswiki/dsh-evolution

⭐ 3 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/veritaswiki/dsh-evolution) · [官网](https://veritaswiki.github.io/dsh-evolution/) · 个人维护 · 中文 README

**为 DSH agent 提供技能库闭环自我进化与人工审阅**

作为 DSH（DeepSeek Harness）的 Cordis 插件运行：回合结束后以只读方式复盘会话，把可复用流程蒸馏成技能草稿，经四道代码级闸门（命名、Frontmatter、禁词、体积路径）后默认只写入 `.staging/`，由人工采纳落库。每次创建、补丁、采纳、归档写入 JSONL 账本并以 SHA-256 内容寻址支持单条回滚；复盘走宿主只读 subagent fork 或任意 OpenAI-compatible 端点；提供桌面 Web 工作台与手机 PWA 审阅界面。要求 Node.js ≥ 20.11 与 DSH 0.2.x `web` profile，自动进化默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回合后只读复盘，识别纠错、新技巧、技能失效三类信号并双重节流
- 四道代码级闸门 + `metadata.createdBy: agent` 归属隔离，不改写用户技能
- JSONL 账本 + SHA-256 blob，支持单条 fail-closed 回滚
- 桌面 Web 工作台与可安装手机 PWA，含完整 HTTP API

## 适用场景

- 让 DSH agent 把对话中总结的排障流程沉淀为可复用技能
- 对 agent 自动生成的技能草稿逐条人工审阅、采纳或驳回
- 需要每次技能变更可追溯、可单独回滚的团队/个人工作流

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: > DSH 内置的 `skill` 工具能加载技能，却不能把新经验写回去。DSH 进化补上写回的那一半：回合结束后只读复盘会话，把可复用流程蒸馏成技能草稿，过四道代码级闸门，然后交给你决定。每次创建、补丁、采纳、归档都记账，任何一
> L51: 2. **复盘是只读的** — 复盘跑在宿主 subagent fork（`subagents.startActivation`，工具白名单 `skill` / `glob` / `grep` / `read`）或一个 OpenA
> L71: |**运行时**|Node.js ≥ 20.11；DSH `>=0.2.2-rc.1 <0.3.0`，`web` profile|

## 星数曲线

```mermaid
xychart-beta
    title "veritaswiki/dsh-evolution 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `da794b07a970` · [字段定义](../../DATASET.md)*
