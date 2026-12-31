# larelgit/shards-engine

⭐ 19 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/larelgit/shards-engine) · [官网](https://github.com/larelgit/shards-engine/blob/main/docs/manual.md) · 个人维护

**可被编码 Agent 从终端游玩与测试的确定性 Rust 游戏引擎**

基于 Bevy 0.20 的 Rust 游戏引擎，为依赖它的游戏提供固定 tick 模拟、物理、角色控制器、数据驱动战斗、程序化区域、NPC、联机、存档、UI 与音频，并可打包发布。引擎本身不含 LLM 或模型调用，而是通过 shards CLI 向外部 Agent（Claude Code、Codex 等）暴露文本世界观察、类型化动作、按需推进时间、回放与快照等接口，供 Agent 或人从终端驱动与调试。游戏仅依赖一个 shards crate，基于模板仓库构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 shards CLI 向外部 Agent 暴露 observe/act/step、回放与快照接口
- 同 seed 同输入确定性复现，回放可跨 Windows/Linux 校验
- 不变量断言与 panic 系统在出错 tick 停止并保存回放，含 fuzz/soak 测试
- 内容为 RON 文件热重载，支持 --headless/--offscreen 无窗口运行

## 适用场景

- 让编码 Agent 从终端游玩、测试与调试基于该引擎的游戏
- 为游戏开发搭建确定性、可回放验证的测试环境
- 以模板仓库为基础创建依赖该引擎的游戏项目

## 场景标签

 · 领域:游戏开发/引擎

## 证据(README 行号)

> L1: Shards: a deterministic game engine in Rust that coding agents can play, test and debug from the terminal
> L25: - **No AI inside.** The engine has no LLM, built-in agent, model call or API key. The game is an environment; an ag
> L16: Shards is built on Bevy 0.20. A game depends on one crate, `shards`, and gets a fixed-tick simulation, physics, a c

## 星数曲线

```mermaid
xychart-beta
    title "larelgit/shards-engine 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-30", "2026-12-31"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-09 18 → 2026-12-31 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `eb79e5aeff42` · [字段定义](../../DATASET.md)*
