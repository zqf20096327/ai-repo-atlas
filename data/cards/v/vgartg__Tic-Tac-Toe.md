# vgartg/Tic-Tac-Toe

⭐ 17 · Java · MIT · 推送 2026-05-21 · [GitHub](https://github.com/vgartg/Tic-Tac-Toe) · [官网](https://vgartg.github.io/Tic-Tac-Toe/) · 个人维护

**全栈井字棋游戏：服务端逻辑带三个难度机器人对手**

Spring Boot 后端承载井字棋游戏逻辑，通过 REST API 提供对局创建、走子、查询与会话删除接口；React 前端以活字印刷报纸风格呈现，支持 SOLO（对机器人）与 DUO（双人轮流）两种模式。机器人分三档：随机落子、启发式策略、完整 minimax（含深度折扣）。游戏状态存于服务端 ConcurrentHashMap，按会话 id 管理；GitHub Pages 部署版本内置 TypeScript 移植，可脱离后端在浏览器端完整运行。需要 JDK 17+ 与 Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- IMPOSSIBLE 难度实现完整 minimax（含深度折扣），LITE/HARD 提供递进难度
- 无状态客户端：游戏状态存服务端，按会话 id 通过 REST API 操作
- Pages 部署版通过 VITE_USE_LOCAL=1 切换为浏览器端游戏逻辑
- 领域层为纯 Java 无 Spring 依赖，配 JUnit 5 单元测试

## 适用场景

- 在线玩井字棋，挑战不同难度的机器人对手
- 双人同屏（hot-seat）对局
- 作为 Spring Boot + React 全栈项目的参考实现

## 场景标签

 · 领域:游戏/全栈示例项目

## 证据(README 行号)

> L10: A full-stack Tic-Tac-Toe pet project. Server-side game logic with two robot opponents,
> L22: - **Two game modes** — `SOLO` (against the robot) and `DUO` (hot-seat for two players)
> L26:  - `IMPOSSIBLE` — full minimax (with depth discount); cannot lose, plays itself to a draw

## 星数曲线

```mermaid
xychart-beta
    title "vgartg/Tic-Tac-Toe 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-30 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0c72cb5ff4b7` · [字段定义](../../DATASET.md)*
