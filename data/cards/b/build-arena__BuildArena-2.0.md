# build-arena/BuildArena-2.0

⭐ 43 · Python · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/build-arena/BuildArena-2.0) · [官网](https://build-arena.github.io/ConstructionChallenge/) · 组织维护 · 中文 README

**让 AI agent 在 Besiege 物理沙盒中建造机器的竞技场**

BuildArena 2.0 将已安装的 Steam 版 Besiege 游戏接入 AI agent 工作流：提供自动启动游戏、机器建造、闭环控制、遥测与时间线回放，通过 Python 接口和 MCP 工具暴露给 agent，使其能建造机器、运行并观察仿真行为。仓库不含游戏本体，需自备正版 Besiege、两个 DLC 及 Workshop 上的 BuildArena ToolKit MOD；另设 Construction Challenge 挑战提交与 BuildArena 1.0（ICML 2026）基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 agent 提供端到端建造工作流：自动启动、建造、闭环控制、遥测、回放
- Python 接口与 MCP 工具接入，setup 自动生成 mcp.json
- 四个自动建造示例（火箭入轨返回等）从 MCP 工具历史 JSON 重建机器
- 构建历史可渲染为带字幕的 MP4 动画（依赖外部 Blender）

## 适用场景

- 让 MCP 兼容的 AI agent 在物理仿真中建造并测试机器
- 参加 Construction Challenge 挑战并提交建造产物
- 回放与渲染 agent 的建造过程动画

## 场景标签

`模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: BuildArena 2.0 is an engineering construction arena where you build with AI
> L13: It gives AI agents an end-to-end engineering workflow in
> L16: replay**, with a Python interface and **MCP tools**. Powered by

## 星数曲线

```mermaid
xychart-beta
    title "build-arena/BuildArena-2.0 星数(近 8 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-18", "2026-11-20", "2026-12-02"]
    y-axis "stars" 34 --> 44
    line [35, 37, 35, 38, 39, 41, 42, 43]
```

2026-10-30 35 → 2026-12-02 43（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `5fac3b77e5fc` · [字段定义](../../DATASET.md)*
