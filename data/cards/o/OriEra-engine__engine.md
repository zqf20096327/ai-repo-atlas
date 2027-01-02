# OriEra-engine/engine

⭐ 36 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/OriEra-engine/engine) · [官网](https://oriera-engine.github.io/engine/) · 组织维护 · 中文 README

**AI 原生开放世界引擎：多端运行时与具身训练场**

以 Rust 编写的 11 层架构世界引擎运行时，覆盖 PC/移动/Web/AR 五端（脑机接口仅预留位），提供 3D AI NPC 对话、AI 导演、自然语言生成粒子世界等能力，并附能力实装状态表。同一内核兼作具身训练场：rapier3d 物理、LeRobotDataset v2.1/v3.0 数据导出、Gymnasium 桥接 stable-baselines3，含 ONNX 推理与训练回归闸门。安装途径含 crates.io、预编译 CLI、git clone 与 Windows 桌面端 Studio。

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

- 11 层架构、五端接入，能力状态逐行标注实装/规划/预留
- 具身仿真台：浏览器/Studio/CLI/Python 四入口导出 LeRobot 训练数据
- oriera-infer 支持 ONNX Runtime 执行器与 13 家供应商预设离线自检
- 跨平台逐位确定性采集与指纹回执、第三方独立校验脚本

## 适用场景

- 搭建可由 AI 驱动、自然语言创作内容的 3D 开放世界原型
- 采集机械臂桌面抓放的确定性训练数据并跑训练闭环
- 在浏览器直接演示 AI NPC 对话与长期记忆

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: **AI 原生、虚实融合、可自演化的开放数字世界运行时**
> L49: OriEra 不是又一个游戏引擎。我们要做的是：在 PC、手机、网页、AR 眼镜（以及未来的脑机接口）上，跑一个**能被 AI 驱动、能持续自我演化、用户可以用自然语言创造内容**的实时 3D 世界。
> L102: |Agent|LangGraph + MCP 协议（v1 规则解析，未来接 LLM）|

## 星数曲线

```mermaid
xychart-beta
    title "OriEra-engine/engine 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2027-01-02"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-12-04 34 → 2027-01-02 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 low · 依据 README sha `c76d5e768133` · [字段定义](../../DATASET.md)*
