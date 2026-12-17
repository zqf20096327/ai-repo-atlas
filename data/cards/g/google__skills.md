# google/skills

⭐ 26,205 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/google/skills) · 组织维护

**给 AI agent 配置 Google 产品技能的官方清单**

Google 官方发布的 Agent Skills 仓库，收录面向 Google 产品与技术的技能（包括 Google Cloud）。技能通过 skills.sh 的 npx 命令安装，安装时可选择具体技能、目标 agent 与安装范围（项目级或全局级），并提供 npx skills update 更新与移除过时技能。README 按类别列出可用技能：Google Cloud 入门、多产品解决方案、AI/ML、基础设施、数据库与分析、开发者工具、应用开发、管理工具、Well-Architected 框架、安全与身份、Web 与应用托管、广告等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.5 天,年发版 0,7 位贡献者
- 涨星:近 1 天 **+27**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800
- 平台:— · 协议:MCP

## 能力要点

- npx skills add 一条命令安装技能并配置到目标 agent
- 支持项目级与全局级两种安装范围
- npx skills update 更新技能并可选移除过时技能
- 技能覆盖 Google Cloud、Gemini、GKE、BigQuery、SecOps 等产品线

## 适用场景

- 为 Claude Code 等 agent 配置 Google Cloud 操作技能
- 让 agent 具备 BigQuery/GKE/SecOps 等产品的领域知识
- 批量管理已安装技能的更新与清理

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L5: This repository contains Agent Skills for Google
> L14: When prompted, select specific skills or all skills, the target agents to
> L31: ## Available Skills

## 星数曲线

```mermaid
xychart-beta
    title "google/skills 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 24218 --> 26322
    line [24393, 24432, 24453, 24479, 24516, 24548, 24587, 24678, 24709, 24772, 25140, 25276, 25351, 25447, 25528, 25576, 25625, 25689, 25774, 25868, 25934, 25983, 26016, 26050, 26093, 26147]
```

2026-11-18 24,393 → 2026-12-17 26,147（+1,754）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `aba91fd65581` · [字段定义](../../DATASET.md)*
