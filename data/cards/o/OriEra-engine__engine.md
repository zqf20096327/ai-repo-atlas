# OriEra-engine/engine

⭐ 35 · Rust · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/OriEra-engine/engine) · [官网](https://oriera-engine.github.io/engine/) · 组织维护 · 中文 README

**AI 原生的跨平台开放 3D 世界引擎与具身训练场**

用 Rust 编写的 11 层架构世界引擎，自称 AI 原生、虚实融合、可自演化，支持 PC/Web/AR 等五端（移动端与 BCI 为规划/预留）。提供 17 个浏览器可玩 demo：AI NPC 对话与长期记忆、AI 导演、自然语言生成粒子世界与文生图/文生 3D；另有具身仿真台档位，通过浏览器、Studio、CLI、Python Gymnasium 桥四个入口采集并导出 LeRobotDataset 训练数据。物理用 rapier，Agent 层用 LangGraph+MCP（v1 规则解析）。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 17 个浏览器可直接打开的 demo，含 AI NPC 对话+长期记忆+AI 导演
- 具身仿真台：rapier3d 机械臂抓放，导出 LeRobotDataset v2.1/v3.0 + npz
- crates.io 提供 oriera-agent 等库，支持 13 家供应商预设离线自检
- 11 层分层架构，Capabilities 位图实现五端接入

## 适用场景

- 在浏览器里体验自然语言驱动的 3D 世界与 AI NPC 对话
- 为机械臂采集可复现的具身智能训练数据集
- 用 cargo add 接入 NPC 记忆/对话/导演的 Rust 认知层

## 场景标签

`Agent 框架` `Agent 记忆` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **AI 原生、虚实融合、可自演化的开放数字世界运行时**
> L38: OriEra 不是又一个游戏引擎。我们要做的是：在 PC、手机、网页、AR 眼镜（以及未来的脑机接口）上，跑一个**能被 AI 驱动、能持续自我演化、用户可以用自然语言创造内容**的实时 3D 世界。
> L101: |Agent|LangGraph + MCP 协议（v1 规则解析，未来接 LLM）|

## 星数曲线

```mermaid
xychart-beta
    title "OriEra-engine/engine 星数(近 10 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-12-05", "2026-12-08"]
    y-axis "stars" 25 --> 36
    line [26, 27, 28, 29, 30, 31, 32, 34, 35, 35]
```

2026-11-08 26 → 2026-12-08 35（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 low · 依据 README sha `60d3c52a889e` · [字段定义](../../DATASET.md)*
