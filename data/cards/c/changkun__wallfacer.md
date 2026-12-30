# changkun/wallfacer

⭐ 118 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/changkun/wallfacer) · [官网](https://changkun.de/tools/wallfacer/) · 个人维护

**给开发者一个从聊天到规格到任务的 agent 编码编排平台**

Wallfacer 是一个自主工程平台：在聊天中讨论想法，写成规格并拆分为任务，agent 在各自的项目副本与分支上执行任务，其他 agent 审查结果，通过后被合并推送；每一步都有开关控制自动化程度。运行在本地计算机上，使用用户已有的模型账号（Claude 订阅、OpenAI API key 等），浏览器控制台中选择工作目录。需安装 Git。提供 HTTP API、定时任务与自动化。项目未到 1.0，命令、设置与 API 可能在版本间变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 聊天→规格→任务→agent 执行→agent 审查→合并的完整工作流
- 任务在独立副本与分支上并行运行，用户文件不受影响
- Routines 按计划启动任务，自动化执行、合并与重复
- wallfacer doctor 命令检查环境配置

## 适用场景

- 把一个想法写成规格并让多个 agent 并行完成拆分后的任务
- 让另一个 agent 审查代码改动后再合并
- 用定时任务让重复性工作自动启动与合并

## 场景标签

`编码 Agent` `代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Wallfacer is an autonomous engineering platform. Agents write code faster than anyone can read it, so it brings the
> L15: It is open source and runs on your computer, with the accounts you already have: Claude, OpenAI, Cursor or another 

## 星数曲线

```mermaid
xychart-beta
    title "changkun/wallfacer 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-30"]
    y-axis "stars" 114 --> 119
    line [115, 116, 117, 118, 118]
```

2026-12-01 115 → 2026-12-30 118（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `91870d4735ad` · [字段定义](../../DATASET.md)*
