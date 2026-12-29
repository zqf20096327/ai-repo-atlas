# Kazama-Suichiku/Houdini-Agent

⭐ 390 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Kazama-Suichiku/Houdini-Agent) · [官网](https://houdini-agent.com/) · 个人维护 · 中文 README

**在 Houdini/UE 内按自然语言搭建节点网络的 AI agent**

运行于 SideFX Houdini 内部并可选驱动 Unreal Engine 编辑器的 AI agent：用户描述场景，它创建与连线节点、编写 VEX 与 Python、保存 HDA、后台渲染并通过截图和错误读取自检修改。提供 Agent/Ask/Plan 三种模式、撤销分组与检查点回滚、40+ 内置技能，支持 Agent Skills、hooks 与外部 MCP 扩展。除图形界面外附带 hagent 命令行工具，Windows 安装器安装，另有 Linux 版 CLI 与源码运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 创建/连线/编辑节点，编写 VEX 与 Python，保存 HDA，变更可撤销或保留
- 驱动运行中的 UE 编辑器：landscapes、PCG、World Partition、Sequencer、Blueprints、Niagara
- Plan 模式先提问并起草分步计划，确认后逐步执行
- 40+ 内置技能（地形、scattering、FLIP、RBD、Karma、USD 等）

## 适用场景

- 用一句描述生成含地形、道路、村庄、水系等要素的程序化场景
- 让非 Houdini 用户通过通俗滑杆和预设调整场景参数
- 在终端用 hagent 查询或修改 Houdini 场景节点

## 场景标签

`代码生成` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  An AI agent that works inside SideFX Houdini — and Unreal Engine. Describe the scene you want. It builds the node n
> L57: - **Models** — DeepSeek, OpenAI, OpenRouter, ChatGPT / Claude / Google subscriptions, or any OpenAI- or Anthropic-c

## 星数曲线

```mermaid
xychart-beta
    title "Kazama-Suichiku/Houdini-Agent 星数(近 12 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 375 --> 391
    line [376, 377, 378, 379, 381, 382, 383, 386, 387, 389, 390, 390]
```

2026-12-09 376 → 2026-12-29 390（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `01eb4c0cf372` · [字段定义](../../DATASET.md)*
