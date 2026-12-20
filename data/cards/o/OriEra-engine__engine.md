# OriEra-engine/engine

⭐ 36 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/OriEra-engine/engine) · [官网](https://oriera-engine.github.io/engine/) · 组织维护 · 中文 README

**AI 原生开放数字世界运行时引擎：自然语言创作与具身训练场**

以 Rust 编写的 11 层架构实时 3D 世界运行时，支持 PC/Web/AR 等五端接入（部分为规划或骨架状态）。提供 18 个浏览器可玩 demo，覆盖 ECS 粒子、WebGPU 渲染、AI NPC 对话与长期记忆、生成式世界；其 15 号具身仿真台以 Rapier 3D 物理导出 LeRobotDataset 训练数据并桥接 Gymnasium。Agent 层采用 LangGraph 与 MCP 协议，v1 为规则解析、预留 LLM 接入。浏览器可零安装在线体验，本地需 Rust 工具链或静态服务运行 Web demo。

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

- 11 层架构内核，PC/Web/AR 等五端接入，BCI 仅预留
- 具身仿真台四入口（浏览器/Studio/CLI/Python），导出 LeRobotDataset v2.1/v3.0 + npz
- Agent 层使用 LangGraph + MCP 协议，oriera-infer 提供 13 家供应商预设离线自检
- 16 号 demo 提供实验性 3DGS 查看器（标准 PLY 输入、EWA 泼溅）

## 适用场景

- 在浏览器里体验和调试 AI 驱动的 3D 世界 demo
- 为具身智能采集可复现的机械臂操作训练数据
- 基于 crates.io 接入 NPC 记忆/对话/导演能力做游戏原型

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L38: OriEra 不是又一个游戏引擎。我们要做的是：在 PC、手机、网页、AR 眼镜（以及未来的脑机接口）上，跑一个**能被 AI 驱动、能持续自我演化、用户可以用自然语言创造内容**的实时 3D 世界。
> L102: |Agent|LangGraph + MCP 协议（v1 规则解析，未来接 LLM）|
> L40: 架构上是 **11 层分层结构**，五端一等公民接入，脑机接口在 v1 只留位不接硬件。

## 星数曲线

```mermaid
xychart-beta
    title "OriEra-engine/engine 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-05", "2026-12-09", "2026-12-20"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-21 34 → 2026-12-20 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `a9e068f3a766` · [字段定义](../../DATASET.md)*
