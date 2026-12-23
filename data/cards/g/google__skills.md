# google/skills

⭐ 26,668 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/google/skills) · 组织维护

**Google 产品与技术的 Agent Skills 官方技能集合**

Google 官方维护的 Agent Skills 仓库，收录面向 Google 产品（以 Google Cloud 为主）的技能清单，按 Google Cloud 入门、AI/ML、基础设施、数据库与分析、开发者工具、安全与身份等十余个类别组织。通过 skills.sh 的 npx 命令安装，可选装部分或全部技能并指定目标 agent 与作用范围，支持更新与清理过期技能。安装前提是环境中可运行 npx（Node.js）。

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

- 通过 npx skills add google/skills 一键安装技能
- 技能覆盖 Google Cloud、BigQuery、GKE、SecOps、Ads 等多产品线
- 支持选择技能、目标 agent 与安装范围（项目或全局）
- 提供 npx skills update 更新并移除过期技能

## 适用场景

- 为支持 Agent Skills 的 agent 配置 Google Cloud 相关技能
- 按需安装 GKE/BigQuery/安全运维等领域的官方技能
- 统一管理与更新已安装的 Google 技能集

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Install via skills.sh
> L5: This repository contains Agent Skills for Google
> L11: npx skills add google/skills
> L31: ## Available Skills

## 星数曲线

```mermaid
xychart-beta
    title "google/skills 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 24336 --> 26880
    line [24548, 24587, 24678, 24709, 24772, 25140, 25276, 25351, 25447, 25528, 25576, 25625, 25689, 25774, 25868, 25934, 25983, 26016, 26050, 26093, 26147, 26205, 26235, 26273, 26335, 26471, 26668]
```

2026-11-24 24,548 → 2026-12-23 26,668（+2,120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8a6ec194db78` · [字段定义](../../DATASET.md)*
