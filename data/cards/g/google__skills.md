# google/skills

⭐ 25,351 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/google/skills) · 组织维护

**为 Google 产品与 Google Cloud 提供 Agent 技能的官方仓库**

Google 官方维护的 Agent Skills 仓库，收录面向 Google 产品与 Google Cloud 的技能集合，按 Google Cloud 入门、多产品解决方案、AI/ML、基础设施、数据库与分析、开发者工具、安全与身份等类别组织条目。通过 skills.sh 的 npx 命令选择技能并安装到目标 agent（可按项目或全局范围配置），支持更新与清理旧版技能。仓库还打包了含 Skills 与 MCP server 的插件，供 Claude Code、Codex、Antigravity CLI 等 agent harness 通过插件市场安装。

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

- 按 AI/ML、基础设施、数据库、安全等类别组织的 Google Cloud 技能清单
- npx skills add/update 一条命令安装与更新技能，可选项目或全局范围
- 打包 Skills + MCP server 的插件，支持 Claude Code / Codex / Antigravity CLI 安装
- 另附 Android、Flutter、Dart、ADK 等额外技能仓库入口

## 适用场景

- 让我的编码 agent 掌握 Google Cloud 操作与排障技能
- 为 GKE、BigQuery、IAM 等场景查找对应的官方技能
- 通过插件市场为 Claude Code 安装 Google 产品插件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: This repository contains Agent Skills for Google
> L33: - **Getting started with Google Cloud**

## 星数曲线

```mermaid
xychart-beta
    title "google/skills 星数(近 26 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 21160 --> 25732
    line [21638, 21677, 21699, 21721, 21764, 21541, 23683, 23924, 24053, 24125, 24242, 24328, 24368, 24393, 24432, 24453, 24479, 24516, 24548, 24587, 24678, 24709, 24772, 25140, 25276, 25351]
```

2026-10-29 21,638 → 2026-12-02 25,351（+3,713）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `2ae7f223e7c8` · [字段定义](../../DATASET.md)*
