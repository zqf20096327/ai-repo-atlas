# OriEra-engine/engine

⭐ 36 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/OriEra-engine/engine) · [官网](https://oriera-engine.github.io/engine/) · 组织维护 · 中文 README

**AI 驱动、可自演化的跨平台开放 3D 世界引擎运行时**

用 Rust 编写的开放数字世界运行时，11 层架构，面向 PC/移动/Web/AR/脑机接口（预留）五端接入。提供 18 个浏览器 demo（AI NPC 对话与记忆、自然语言改写物理法则、文生图/文生 3D 等），以及具身仿真台：Rapier 3D 物理机械臂抓放任务，经浏览器、Studio、CLI、Python（Gymnasium 桥）四入口导出 LeRobotDataset 训练数据。Agent 层使用 LangGraph 与 MCP 协议，v1 为规则解析。桌面端 Studio 提供免命令行打包版，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 层架构与五端接入，Web 端 demo 已在浏览器可玩
- 具身仿真台四入口采集，直出 LeRobotDataset v2.1/v3.0 数据
- Agent 层基于 LangGraph + MCP，含 NPC 记忆与 AI 导演
- 能力状态表逐项标注实装/规划/预留

## 适用场景

- 在浏览器里运行 AI NPC 与自然语言生成世界的 demo
- 采集机械臂抓放训练数据并接入 Gymnasium 训练
- 基于 11 层内核开发 AI 原生游戏原型

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **AI 原生、虚实融合、可自演化的开放数字世界运行时**
> L111: |Agent|LangGraph + MCP 协议（v1 规则解析，未来接 LLM）|
> L27: **不重造物理引擎，不重造数据集格式**——把自己做成便宜、可复位、可回放的训练场（world as benchmark）。物理与数据出口对接开源标准：Rapier 3D 接触物理 × LeRobotDataset v2.1 训练

## 星数曲线

```mermaid
xychart-beta
    title "OriEra-engine/engine 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-09", "2026-12-29"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-30 34 → 2026-12-29 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bc7806d901f1` · [字段定义](../../DATASET.md)*
