# mingti-org/phyai

⭐ 173 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/mingti-org/phyai) · [官网](https://phyai.mintlify.app/) · 组织维护 · 中文 README

**Physical AI 模型低延迟推理引擎：云端服务与端侧部署**

面向 Physical AI 的低延迟优先推理引擎，运行策略/动作模型等时延敏感负载，覆盖 VLA（π0、π0.5、GR00T N1.7、MiniCPM-Robot 等）、WAM 与基础模型三类。机制上支持 DP/TP/CFG 并行扩展到 GPU 集群、Jetson 边缘设备运行、kernel policy YAML 控制的 PTQ 量化（INT4/FP8 等），并通过 phyai-gateway 实现多主机服务与 LeRobot 客户端接入。源码或 nightly 包安装，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 VLA、WAM、基础模型三类 Physical AI 模型推理
- 支持 DP/TP/CFG 并行与多主机 gateway 服务，兼容 LeRobot 客户端
- kernel policy YAML 控制逐层量化精度与执行内核（INT4/INT8/FP8/MXFP4/NVFP4）
- 支持 NVIDIA Jetson 边缘设备及 AMD/Hygon/MetaX/Iluvatar 等国产与替代硬件（实验性）

## 适用场景

- 部署机器人策略模型到 Jetson 边缘设备做闭环控制
- 在 GPU 集群上多主机并行服务 VLA 模型
- 对未量化 checkpoint 做 PTQ 量化以降低推理延迟
- LIBERO 等环境的 RL rollout 推理后端

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L10: **PhyAI** (pronounced "phi") is a **latency-first serving engine for Physical AI**.
> L42: - 🚀 Runs on NVIDIA Jetson edge devices
> L175: PhyAI is a latency-first, open-source serving engine for Physical AI. It is being adopted by companies working acr

## 星数曲线

```mermaid
xychart-beta
    title "mingti-org/phyai 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-22"]
    y-axis "stars" 157 --> 174
    line [158, 159, 160, 161, 160, 171, 172, 173, 173]
```

2026-11-23 158 → 2026-12-22 173（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `938fb0597a55` · [字段定义](../../DATASET.md)*
