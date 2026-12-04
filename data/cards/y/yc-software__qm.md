# yc-software/qm

⭐ 16,201 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/yc-software/qm) · [官网](https://labs.ycombinator.com/qm) · 组织维护

**团队共享的多用户 agent 运行框架：Slack/Web 自托管部署**

QM 是一个面向团队的多人 agent harness，可在自有云上用自有模型与密钥运行，提供 Slack 与 Web 两种接入面。每个成员和房间有独立的隔离工作区、作用域记忆、文件、权限、定时任务与持久沙箱。核心架构：Postgres 持久层保存会话与状态，Node/TypeScript + Fastify 的 core 通过固定工具面执行命令，沙箱内工具持久保留；提供 org 级管理配置、安全姿态（Strict/Auto/Dangerous）、内容筛查与命令策略。部署依赖 Postgres，通过 `@yc-software/qm` 包的 CLI 初始化到 AWS/Render/Fly 等平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.1 天,年发版 22,21 位贡献者
- 涨星:近 1 天 **+11**(自 20261016 起算)
- 平台:WEB · 协议:—

## 能力要点

- 按人/房间隔离的作用域记忆、文件、权限与持久沙箱
- Slack 与 Web 双接入面，身份与配置跨端一致
- org 级管理控制：模型可选范围、安全姿态、命令审批策略
- 定时任务、watch 与入站 webhook 的后台常驻执行

## 适用场景

- 团队在 Slack 频道中共享协作同一个 agent
- 在自有云账号上自托管一个多用户 agent 平台
- 让 agent 定期处理邮件分拣、CI 监控、仓库维护等后台工作
- 为组织构建可发布给特定人群的内部应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A multiplayer agent harness for teams. In Slack and on the web.**
> L16: team, but it quickly gets complex. QM is designed for teams. Everyone gets
> L81: Every turn runs through a central core, which can use a variety of models

## 星数曲线

```mermaid
xychart-beta
    title "yc-software/qm 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 15459 --> 16268
    line [15590, 15597, 15526, 15655, 15677, 15684, 15690, 15698, 15700, 15709, 15715, 15728, 15740, 15746, 15749, 15759, 15761, 15772, 15790, 15797, 15806, 15877, 16047, 16129, 16166, 16201]
```

2026-11-01 15,590 → 2026-12-04 16,201（+611）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `bbf6e6570a65` · [字段定义](../../DATASET.md)*
