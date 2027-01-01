# AberChiong/stardew-watch

⭐ 4 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/AberChiong/stardew-watch) · 个人维护 · 中文 README

**给 Stardew Valley 玩家的 24/7 联机专用服务器，带 AI 主机与仪表盘**

以 Docker Compose 一键部署的 Stardew Valley 1.6 专用服务器，游戏服务器、AI 主机与 Web 仪表盘共享一个容器。AI 主机默认自主游玩并规划农活，可在聊天中请求查攻略或同行，大额消费需管理员批准；不设 LLM_API_KEY 时可零 token 运行。仪表盘提供在线状态、AI 记忆编辑、作物收益计算、箱子整理、Wiki 查询、备份下载与 SMAPI 控制台，支持桌面与移动端。需 x86_64 常开机器，无原生 ARM64 支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 24/7 联机服务器，无人时 ALOS 冻结游戏时间并降载省电
- AI 共玩主机：自主规划农活、聊天交互、消费审批
- 移动端友好的 Dashboard：记忆编辑、收益计算、Wiki、运维
- docker compose 一条命令构建启动，Intel iGPU 加速可选

## 适用场景

- 和朋友共有一台 NAS 或小主机，全天候开 Stardew Valley 联机服
- 让 AI 主机陪玩并帮忙做农活规划
- 用手机随时查看农场状态、批准消费和查 Wiki

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L4:  Run a 24/7 Stardew Valley co-op server with an AI host and a mobile-friendly web dashboard.
> L19: This project lets you run a lightweight 24/7 Stardew Valley dedicated server with an AI co-op host and web dashboar
> L29: - **Autonomous AI host & helper**: By default the AI plays on its own and plans chores. Ask it in chat to look up g
> L93: > Measured from a real 1-month co-op server (68.9 active hours, ~1.3M–1.5M uncached input tokens/hour). Includes a 

## 星数曲线

```mermaid
xychart-beta
    title "AberChiong/stardew-watch 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-27 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `88e97e186cf3` · [字段定义](../../DATASET.md)*
