# mingti-org/phyai

⭐ 161 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/mingti-org/phyai) · [官网](https://phyai.mintlify.app/) · 组织维护 · 中文 README

**Physical AI 模型的低延迟推理服务引擎**

PhyAI 定位为面向 Physical AI 的 latency-first 推理服务引擎，主要运行策略/动作类模型（VLA、WAM）等交互式系统中的低延迟负载。支持云上多主机服务与 Jetson 边缘端部署，通过 DP/TP/CFG 并行扩展到 GPU 集群，使用 FlashInfer 与 Humming 的高性能内核，并提供基于 kernel policy YAML 的加载时后训练量化。维护者来自北京邮电大学团队，采用 MIT 许可，通过 uv 安装，含 phyai-gateway 多主机网关与 LeRobot 客户端支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 NVIDIA Jetson 边缘设备与 GPU 集群（DP/TP/CFG 并行）
- 通过 kernel policy YAML 支持 INT4/INT8/FP8/MXFP4/NVFP4 量化
- phyai-gateway 支持多主机服务、健康检查与无状态请求分发
- 支持 PI0/PI0.5、GR00T N1.7、Cosmos3 等多类 VLA/WAM 模型

## 适用场景

- 在机器人交互系统中低延迟运行 VLA 策略模型
- 在 Jetson 边缘设备上部署量化后的 Physical AI 模型
- 跨多台机器组成 GPU 集群做可扩展的模型服务
- 为 PPO 训练流程提供 PI0.5 rollout 推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L10: **PhyAI** (pronounced "phi") is a **latency-first serving engine for Physical AI**.
> L40: - 🚀 Scales to GPU clusters with DP, TP, and CFG parallelism

## 星数曲线

```mermaid
xychart-beta
    title "mingti-org/phyai 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 134 --> 163
    line [141, 136, 148, 150, 151, 153, 156, 157, 158, 159, 160, 161, 161]
```

2026-11-02 141 → 2026-12-05 161（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4b7348178585` · [字段定义](../../DATASET.md)*
