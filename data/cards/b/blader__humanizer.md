# blader/humanizer

⭐ 81,208 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/blader/humanizer) · [官网](https://skills.sh/blader/humanizer) · 个人维护

**给 agent 用的英文文本去 AI 味改写技能**

一个面向 AI 编码代理的技能（SKILL.md）：让 Claude Code、Codex、Cursor 等代理按 26 种写作模式检查并改写英文文本，去除程式化措辞、修饰性加粗、被动句等 AI 写作痕迹，支持按用户提供的写作样本匹配个人文风。可编辑文件时保留代码、数据与链接目标。限制：可能补充草稿中不存在的事实，发布前需人工核对；要求 Claude Code 2.1.142 以上版本（插件方式）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.5 天,年发版 6,22 位贡献者
- 涨星:近 1 天 **+400**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800

## 能力要点

- 基于 Wikipedia "Signs of AI writing" 整理的 26 种写作模式检查
- 提供写作样本以匹配个人文风、节奏与用词
- 支持纯重写、带修改说明、仅反馈、文件批量编辑四种用法
- 编辑文件时保留代码、数据、元数据与链接目标

## 适用场景

- 把 AI 生成的邮件、公告改写成自己的语气再发出
- 检查文档中残留的 AI 写作模式而不重写
- 批量清理项目文档里的营销腔与套话

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Make AI writing sound like you.** An editing skill for English prose.
> L47: Humanizer checks 26 writing patterns drawn from Wikipedia’s Signs of AI writing and real edits. Star Humanizer to k
> L83: You can also use `/humanizer` in clients that support skill shortcuts. When editing files, Humanizer reads each one

## 星数曲线

```mermaid
xychart-beta
    title "blader/humanizer 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 68789 --> 82033
    line [69892, 70337, 70791, 71232, 71629, 71943, 72281, 72749, 73568, 73967, 74319, 74621, 74981, 75510, 76116, 76604, 77056, 77338, 77683, 78088, 78898, 79309, 79671, 80007, 80405, 80930]
```

2026-11-17 69,892 → 2026-12-16 80,930（+11,038）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2c6d16ad159c` · [字段定义](../../DATASET.md)*
