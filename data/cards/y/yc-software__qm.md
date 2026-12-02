# yc-software/qm

⭐ 16,129 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/yc-software/qm) · [官网](https://labs.ycombinator.com/qm) · 组织维护

**团队共享的多用户 agent 运行框架，部署在自己云上**

QM 是面向团队的多用户 agent 框架：每人拥有隔离的工作区（作用域化的记忆、文件、权限、定时任务与持久沙箱），同时可在 Slack 频道、群消息与项目中协作使用同一 agent。核心以 TypeScript 运行在 Node 上，依赖 Postgres 持久化；agent 通过固定工具面（含 execute 沙箱命令）执行后台工作。支持自选与切换模型、org 级管理与三种安全姿态（Strict/Auto/Dangerous）、内容筛查与命令策略，通过 @yc-software/qm CLI 部署到 AWS/Render/Fly 等自有云账户。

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

- 每人/每房间独立作用域：记忆、文件、权限、crons、持久沙箱
- Slack 与 Web 双端同身份，agent 常驻运行（定时与 webhook 触发）
- org 级管理与三种安全姿态（Strict/Auto/Dangerous）及命令策略
- 通过部署目录与 qm CLI 自定义工具、技能、沙箱镜像与基础设施

## 适用场景

- 为整个团队部署共享的 AI 助手并保持每人工作区隔离
- 让 agent 定时处理收件箱分拣、监控 CI、发布项目更新
- 在自己的云账户与自选模型上运行团队 agent 服务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A multiplayer agent harness for teams. In Slack and on the web.**
> L81: Every turn runs through a central core, which can use a variety of models
> L92: The core runs TypeScript directly on Node and uses Fastify for HTTP. The Slack plugin

## 星数曲线

```mermaid
xychart-beta
    title "yc-software/qm 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 15466 --> 16189
    line [15570, 15583, 15590, 15597, 15526, 15655, 15677, 15684, 15690, 15698, 15700, 15709, 15715, 15728, 15740, 15746, 15749, 15759, 15761, 15772, 15790, 15797, 15806, 15877, 16047, 16129]
```

2026-10-30 15,570 → 2026-12-02 16,129（+559）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `493952d2160e` · [字段定义](../../DATASET.md)*
