# mingti-org/phyai

⭐ 172 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mingti-org/phyai) · [官网](https://phyai.mintlify.app/) · 组织维护 · 中文 README

**面向机器人开发者的 Physical AI 模型低延迟推理服务引擎**

PhyAI 是一个面向 Physical AI 的低延迟优先推理服务引擎，针对策略/动作模型等交互式工作负载设计。支持的模型类别覆盖 VLA（π0、π0.5、GR00T N1.7 等）、WAM（Cosmos3-Nano-Policy、DreamZero 等）与基础模型，支持 DP/TP/CFG 并行与 INT4/INT8/FP8 等量化，可在 NVIDIA Jetson 边缘设备运行，也可通过 phyai-gateway 进行多主机分布式服务。安装支持源码构建与 nightly 包两种途径，另有 AMD ROCm、Hygon、MetaX 等实验性适配。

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

- 支持 VLA/WAM/基础模型三类 Physical AI 模型的推理服务
- 支持 DP、TP、CFG 并行，可通过 phyai-gateway 进行多主机服务
- 通过 kernel policy YAML 控制层量化与执行内核（INT4/INT8/FP8/MXFP4/NVFP4）
- 支持 NVIDIA Jetson 边缘设备，另有 AMD/Hygon/MetaX 实验性适配

## 适用场景

- 在 Jetson 等边缘设备上部署机器人 VLA 策略模型
- 搭建多主机 GPU 集群服务 Physical AI 模型
- 对模型进行训练后量化以降低推理延迟

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L10: **PhyAI** (pronounced "phi") is a **latency-first serving engine for Physical AI**.
> L11: It is designed first for latency critical workloads, such as policy and action
> L134: You can run model servers on separate machines and connect them through
> L161: Clients use the gateway host's HTTP port `30000` or gRPC port `50111`. The gateway

## 星数曲线

```mermaid
xychart-beta
    title "mingti-org/phyai 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 155 --> 173
    line [156, 157, 158, 159, 160, 161, 160, 171, 172, 172]
```

2026-11-18 156 → 2026-12-17 172（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `93cf9502a612` · [字段定义](../../DATASET.md)*
