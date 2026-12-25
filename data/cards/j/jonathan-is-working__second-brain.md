# jonathan-is-working/second-brain

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/jonathan-is-working/second-brain) · 个人维护

**本地优先的第二大脑：写日记自动生成任务、记忆与周计划**

Rust 编写的 local-first 个人知识工具：用自然语言写每日笔记，由 sb ingest 对每篇变更笔记做一次模型调用，抽取带日期与优先级的任务、可检索的记忆和周计划；支持全文搜索（无模型调用）与 sb ask 引用带日期出处的问答。数据为 Markdown 加单个 SQLite 文件，模型可选 Claude/Codex CLI 或 Anthropic API，也可完全离线运行。提供 Web 与终端两种界面，另有独立记忆引擎 crate 供二次开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言笔记抽取为带日期、优先级的任务（每篇变更笔记一次模型调用）
- sb ask 从笔记回答问题并引用带日期来源
- Markdown + 单 SQLite 文件，模型可选（Claude/Codex/Anthropic API 或不用模型）
- sb-memory crate 提供带历史、更正与可验证擦除的记忆引擎

## 适用场景

- 每天写一段流水账，自动整理出任务清单和今日议程
- 对过去的笔记提问并核对引用出处
- 把工作时段排进日历，规划未来一周
- 完全离线本地管理个人笔记与记忆

## 场景标签

`知识库管理` `AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: **Write your day in plain words. Get tasks, a searchable memory and a planned week.**
> L48: - **Memory you can question** - search or ask, and get answers quoting the dated note they come from
> L50: - **Your files, your model** - Markdown plus SQLite; Claude, Codex, the Anthropic API or none

## 星数曲线

```mermaid
xychart-beta
    title "jonathan-is-working/second-brain 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `46430a387e17` · [字段定义](../../DATASET.md)*
