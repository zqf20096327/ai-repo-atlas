# google/skills

⭐ 25,689 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/google/skills) · 组织维护

**为 AI Agent 提供 Google 产品与技术的技能集合仓库**

Google 官方维护的 Agent Skills 仓库，收录面向 Google 产品与 Google Cloud 的技能条目，按入门、多产品方案、AI/ML、基础设施、数据库与分析、开发工具、安全身份等十余个类别组织，覆盖 GKE、BigQuery、TPU/GPU 排障、IAM、广告 SDK 等主题。通过 skills.sh 的 npx 命令安装并可选择性更新与移除过期技能；另捆绑包含 Skills 与 MCP 服务器的产品插件，可配置到 Claude Code 等 agent harness。需 Node.js/npm 环境运行安装器。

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

- 按十余个类别组织的大量 Google Cloud/产品技能条目
- npx skills add/update 一条命令安装与更新技能
- 捆绑 Skills + MCP 服务器的产品插件
- 支持配置到 Claude Code 等 agent harness

## 适用场景

- 为使用 Google Cloud 的 AI Agent 添加领域技能
- 让编码类 agent harness 获取 Google 产品插件
- 按需安装和更新团队所需的 Google 技能集合

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: This repository contains Agent Skills for Google
> L31: ## Available Skills
> L284: This repo also bundles Google product plugins (Skills + MCP servers) for agent harnesses.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2845e42a7472` · [字段定义](../../DATASET.md)*
