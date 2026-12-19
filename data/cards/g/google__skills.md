# google/skills

⭐ 26,273 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/google/skills) · 组织维护

**Google 官方 Agent Skills 集合：为 AI agent 提供操作 Google 产品与 GCP 的技能**

Google 官方维护的 Agent Skills 仓库，收录覆盖 Google Cloud 与 Google 产品的技能包，按入门、多产品方案、AI/ML、基础设施、数据库分析、开发工具、应用开发、管理工具、Well-Architected 框架、安全身份、托管与广告等类别组织。通过 skills.sh 的 npx 命令安装，安装时可选择具体技能、目标 agent 及项目级或全局作用域，并支持更新与移除过时技能。技能内容涵盖 GKE、BigQuery、IAM、Gemini API、Genkit、Cloud Run 等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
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

- 覆盖 GCP 各产品线的官方 Agent Skills 目录
- npx skills add 一条命令安装，可选技能、目标 agent 与作用域
- 支持 npx skills update 更新并移除过时技能
- 分类组织：AI/ML、基础设施、数据库、安全等十余个类别

## 适用场景

- 让 AI agent 获得操作 Google Cloud（GKE/BigQuery/IAM 等）的能力
- 为 agent 配置 Google Cloud 架构与运维排障类技能
- 按需为项目或全局环境安装选定的技能集

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: This repository contains Agent Skills for Google
> L11: npx skills add google/skills
> L31: ## Available Skills

## 星数曲线

```mermaid
xychart-beta
    title "google/skills 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 24275 --> 26413
    line [24453, 24479, 24516, 24548, 24587, 24678, 24709, 24772, 25140, 25276, 25351, 25447, 25528, 25576, 25625, 25689, 25774, 25868, 25934, 25983, 26016, 26050, 26093, 26147, 26205, 26235]
```

2026-11-20 24,453 → 2026-12-19 26,235（+1,782）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4cbcb2238a9e` · [字段定义](../../DATASET.md)*
