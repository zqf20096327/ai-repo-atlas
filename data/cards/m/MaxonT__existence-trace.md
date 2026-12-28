# MaxonT/existence-trace

⭐ 25 · Python · MIT · 推送 2026-11-20 · [GitHub](https://github.com/MaxonT/existence-trace) · [官网](https://maxont.github.io/existence-trace/) · 个人维护 · 中文 README

**让 AI 读取个人日记、生成情绪报告并沉淀为规则的自托管工具**

existence-trace 是一个命令行日记系统：AI 每天通过 PAD 情绪、G（安全/希望）、XP（成长）三个视角读取用户日记并生成报告；不确定时向用户提问，回答被固化为版本化规则；规则被应用时记录前后对照的回执，每周审计未应用的规则。数据为用户自有文件夹中的 Markdown，可用 git 版本管理；AI 运行时仅授予运行 etrace 命令与读取数据目录两个工具。仅依赖 Python 标准库（3.11+），MIT 许可，明示非临床工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三视角（PAD/G/XP）日记报告生成与图表输出
- 反馈→规则→回执→每周审计的偏好闭环
- 支持任意 OpenAI 兼容 API，密钥不经数据目录、不入命令行
- 一键导入 .md/.txt/Day One 旧日记，原文逐字保护

## 适用场景

- 把多年的日记导入并让 AI 生成每日情绪与成长报告
- 让 AI 通过提问把我的偏好沉淀成可审计的规则
- 在本地文件中保存 AI 对我的记忆，随时 grep、备份、删除

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L7:  An AI that reads your journal every day, asks you where it is unsure, turns your answers into rules, and has to pro
> L31: - **It reads.** Each day it writes a report through three lenses: emotion (PAD), stability and exploration (G), gro
> L119: `etrace run` uses any AI API you give it. Pick a service and answer two questions (key, model):

## 星数曲线

```mermaid
xychart-beta
    title "MaxonT/existence-trace 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-27", "2026-12-28"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-29 23 → 2026-12-28 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0e7c18e561fe` · [字段定义](../../DATASET.md)*
