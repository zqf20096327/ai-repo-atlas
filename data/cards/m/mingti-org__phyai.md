# mingti-org/phyai

⭐ 173 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mingti-org/phyai) · [官网](https://phyai.mintlify.app/) · 组织维护 · 中文 README

**面向机器人开发者的 Physical AI 模型低延迟推理引擎**

PhyAI 是面向 Physical AI 的延迟优先推理服务引擎，针对策略/动作模型等交互式低延迟负载设计，支持 VLA、WAM 及基础生成模型，覆盖 π0/π0.5、GR00T N1.7、MiniCPM-Robot 等模型。机制上提供 DP/TP/CFG 并行、FlashInfer 与 Humming 内核、加载时 PTQ 量化（kernel policy YAML 控制），支持 NVIDIA Jetson 边缘设备与 GPU 集群，并通过 phyai-gateway 实现多主机服务与 LeRobot 客户端接入。安装需从源码或 nightly 包获取，多款国产 GPU 支持为实验性。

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

- 低延迟推理服务，支持策略/动作模型闭环运行
- DP/TP/CFG 并行与 INT4/INT8/FP8/MXFP4/NVFP4 量化
- phyai-gateway 多主机服务，HTTP/gRPC 客户端接入
- 支持 Jetson 边缘设备及 AMD/Hygon/MetaX/Iluvatar 等多款 GPU（实验性）

## 适用场景

- 为机器人 VLA 策略模型部署低延迟推理服务
- 在 Jetson 边缘设备上运行动作模型
- 用网关在多台机器上扩展模型服务副本
- 对未量化 checkpoint 做加载时 PTQ 量化推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **PhyAI** (pronounced "phi") is a **latency-first serving engine for Physical AI**.
> L11: It is designed first for latency critical workloads, such as policy and action
> L33: - [2026/10] Support PhyAI gateway for multi-host serving and LeRobot clients.

## 星数曲线

```mermaid
xychart-beta
    title "mingti-org/phyai 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-24"]
    y-axis "stars" 158 --> 174
    line [159, 160, 161, 160, 171, 172, 173, 173]
```

2026-11-25 159 → 2026-12-24 173（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8d7cb1e6b1f8` · [字段定义](../../DATASET.md)*
