# luchasarie/bro-skill

⭐ 514 · Shell · MIT · 推送 2026-12-04 · [GitHub](https://github.com/luchasarie/bro-skill) · 个人维护

**让 agent 用大白话重讲上一条回答的 /bro 技能**

一个单文件（SKILL.md）的 Agent Skills 格式技能：当上一条回答过于晦涩、术语密集或正式时，输入 /bro 即要求助手以口语化方式重讲自己的上一条消息；也可粘贴错误信息、邮件、法律条文等外部文本让其重讲。内置规则约束：只重讲不新答、不调用工具、事实内容逐字保留、保持原文语言。安装脚本检测已装 agent CLI 并写入对应 skills 目录，支持 Hermes、Claude Code、Cursor、Codex、opencode，并为缺少斜杠命令机制的宿主生成包装命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 SKILL.md 技能，兼容 Agent Skills 格式的任意 agent
- 为 Claude Code 与 opencode 生成含 $ARGUMENTS 的斜杠命令包装
- 重讲规则：不新增信息、事实逐字保留、同语言输出
- install.sh 自动检测已装工具并分别写入，可 --all 强制安装

## 适用场景

- 看不懂 agent 的技术性长回答时一键重讲
- 粘贴报错信息或法律条文等外部文本请求通俗解释
- 在 Hermes/Claude Code/Codex/Cursor/opencode 间统一使用同一技能

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L6: Format: Agent Skills
> L17: It's one markdown file. The whole skill is `SKILL.md`.
> L21: Works with any agent that reads the Agent Skills format — and ships thin slash-command wrappers where a skill alone

## 星数曲线

```mermaid
xychart-beta
    title "luchasarie/bro-skill 星数(近 17 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 489 --> 516
    line [491, 494, 497, 500, 502, 505, 506, 505, 506, 508, 509, 510, 511, 512, 513, 514, 514]
```

2026-12-05 491 → 2027-01-02 514（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `89bab595e152` · [字段定义](../../DATASET.md)*
