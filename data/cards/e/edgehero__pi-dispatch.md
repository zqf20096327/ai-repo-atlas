# edgehero/pi-dispatch

⭐ 202 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**让开发者在后台并行运行多个 AI 编码代理的自托管调度器**

围绕 pi 编码代理构建的后台运行调度工具：代理在密封的一次性 Docker/Podman 容器中执行任务，花费超限前先做检查并拒绝，所有任务在一个网页控制台上实时呈现。支持按工作类型从'环内'到'环外'渐进移交控制，GitHub/GitLab 项目默认停在提议变更处由人决定合入。免费开源，AI 调用费用由用户自有 provider key 或订阅承担。安装需 Node.js 22.19+ 与 Docker，macOS/Linux 支持浏览器引导设置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个任务在一次性密封容器中运行，结束后丢弃
- 花费限额在支出发生前检查，超限即拒绝
- 触发规则支持定时、issue 标签、评论等启动方式
- 控制台单页实时查看全部任务与 Zero touch 统计

## 适用场景

- 夜间定时自动整理代码或修复带标签的 issue
- 让一个代理写代码、另一个代理做审查
- 在自有服务器上长期托管多个后台编码代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L19: a sealed box that is thrown away afterwards, stops at the spending limit you set, and shows up live on one web page
> L24: It is free and open source. You pay your AI provider for what the agent uses, or use a subscription you already hav

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 186 --> 204
    line [187, 195, 196, 197, 196, 197, 198, 199, 200, 201, 202, 203, 202, 202]
```

2026-11-07 187 → 2026-12-07 202（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `137b1751ea24` · [字段定义](../../DATASET.md)*
