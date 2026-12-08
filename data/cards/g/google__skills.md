# google/skills

⭐ 25,774 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/google/skills) · 组织维护

**Google 产品与 Google Cloud 的官方 Agent Skills 集合**

Google 官方维护的 Agent Skills 仓库，收录面向 Google 产品与 Google Cloud 的技能条目，按 Google Cloud 入门、AI/ML、基础设施、数据库与分析、开发者工具、安全与身份、广告等十余个类别组织，涵盖 GKE、BigQuery、Gemini、Genkit、SecOps 等产品线。通过 skills.sh 提供 npx 安装与更新命令，安装时可选择具体技能、目标 agent 与作用范围（项目或全局）；仓库还捆绑面向 agent harness 的产品插件（Skills + MCP 服务器）。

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

- 按 10+ 类别组织的 Google 产品/Google Cloud Agent Skills 目录
- npx skills add/update 一条命令安装与更新，可选项目级或全局作用范围
- 捆绑 Skills + MCP 服务器形式的 agent harness 插件
- 覆盖 Gemini/Agent Platform、GKE、BigQuery、SecOps 等产品线技能

## 适用场景

- 为支持的 agent 配置 Google Cloud 操作相关技能
- 让 AI agent 具备 BigQuery/GKE 等产品的使用与排障知识
- 通过插件形式给 agent harness 接入 Google 产品 MCP 服务器

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L5: This repository contains Agent Skills for Google
> L31: ## Available Skills
> L286: This repo also bundles Google product plugins (Skills + MCP servers) for agent harnesses.

## 星数曲线

```mermaid
xychart-beta
    title "google/skills 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 21127 --> 26103
    line [21541, 23683, 23924, 24053, 24125, 24242, 24328, 24368, 24393, 24432, 24453, 24479, 24516, 24548, 24587, 24678, 24709, 24772, 25140, 25276, 25351, 25447, 25528, 25576, 25625, 25689, 25689]
```

2026-11-07 21,541 → 2026-12-08 25,689（+4,148）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `91d095346292` · [字段定义](../../DATASET.md)*
