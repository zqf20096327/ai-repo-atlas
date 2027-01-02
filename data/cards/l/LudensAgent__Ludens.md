# LudensAgent/Ludens

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/LudensAgent/Ludens) · [官网](https://ludensagent.com) · 个人维护 · 中文 README

**游戏无关的自主游戏 Agent 框架：认知运行时+技能执行+本地控制台**

TypeScript monorepo 实现的游戏无关自主游戏 Agent 框架，分层为 Web Console/控制平面（本地 HTTP/SSE API 与 CLI）、组合内核、Mind Runtime 认知核心、技能契约与执行引擎、记忆/知识/空间认知资源包，游戏接入经适配器目录静态装配。Agent 自选目标与策略，玩法逻辑不硬编码进核心；内置 openai-compatible/deepseek LLM Provider，自带 8×8 gridworld 参考适配器可离线冒烟测试，连接 Minecraft Java 1.20.1 需另装适配器包。需 Node.js 24+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- L0-L5 分层架构：Mind Runtime 与游戏适配器解耦，游戏无关
- 本地 HTTP/SSE 控制平面 + React/Three.js Web 控制台（3D Voxel Atlas、会话观察、审计日志）
- 技能系统：append-only 注册表、Schema-1 IR、AST 校验、Worker 隔离执行与检查点回放
- 内置 openai-compatible / deepseek Provider 与 gridworld 离线参考适配器

## 适用场景

- 让 LLM Agent 在 Minecraft 等游戏中长期自主运行并执行技能
- 通过本地控制台观察会话、LLM 轨迹与技能指标
- 无外部游戏客户端时用 gridworld 适配器做离线冒烟验证
- 嵌入自有工程复用 MindRuntime 工厂构建游戏 Agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7:  A game-agnostic autonomous game Agent framework
> L75: Ludens is a game-agnostic autonomous game Agent framework built as a TypeScript monorepo.
> L114: - **Mind Runtime (`@ludensagent/core`)**: game-agnostic cognitive core orchestrating Sessions, Runs, the Agent Loo

## 星数曲线

```mermaid
xychart-beta
    title "LudensAgent/Ludens 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `672de058673b` · [字段定义](../../DATASET.md)*
