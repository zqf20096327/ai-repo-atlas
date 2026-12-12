# google/skills

⭐ 25,983 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/google/skills) · 组织维护

**为 agent 提供谷歌产品与技术技能包的官方仓库**

Google 官方维护的 Agent Skills 仓库，收录面向 Google 产品与技术的技能包，覆盖 Google Cloud 入门与 IAM、多产品解决方案、AI/ML（Agent Platform、Gemini、Genkit）、GKE 与基础设施、数据库分析、开发者工具、安全身份、广告等十余个类别。通过 skills.sh 的 npx 命令安装，安装时可选择具体技能、目标 agent 及项目级或全局作用域，并支持 npx skills update 更新与移除过期技能。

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

- npx skills add 一条命令安装，可选技能、目标 agent 与作用域
- 技能按 10+ 类别组织：AI/ML、基础设施、数据库、安全、广告等
- 覆盖 Agent Platform、Gemini、Genkit、GKE、BigQuery、SecOps 等产品线
- 提供 npx skills update 更新与清理过期技能

## 适用场景

- 为支持 Agent Skills 的 agent 配置 Google Cloud 操作技能
- 让 agent 具备 BigQuery/GKE 等产品的排障与运维知识
- 按 Well-Architected 各支柱为 agent 加载架构最佳实践技能

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: This repository contains Agent Skills for Google
> L31: ## Available Skills

## 星数曲线

```mermaid
xychart-beta
    title "google/skills 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 23945 --> 26114
    line [24125, 24242, 24328, 24368, 24393, 24432, 24453, 24479, 24516, 24548, 24587, 24678, 24709, 24772, 25140, 25276, 25351, 25447, 25528, 25576, 25625, 25689, 25774, 25868, 25934]
```

2026-11-13 24,125 → 2026-12-12 25,934（+1,809）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `437b855a34c1` · [字段定义](../../DATASET.md)*
