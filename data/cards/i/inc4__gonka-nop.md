# inc4/gonka-nop

⭐ 23 · Go · MIT · 推送 2026-11-24 · [GitHub](https://github.com/inc4/gonka-nop) · 组织维护

**为 Gonka 网络运维者提供一键部署 GPU 推理节点的 CLI**

一条命令部署 Gonka 去中心化网络上的 GPU 推理节点：自动检测 GPU 并配置 NVIDIA 运行时，按 full/network/mlnode 三种拓扑生成 docker-compose 与配置文件，部署容器并内置安全加固（端口绑定 127.0.0.1、DDoS 防护、禁用链 API）。提供节点健康状态查看、滚动更新、故障修复、链上注册与抵押管理等 20+ 子命令。安装为单个二进制文件，通过 curl 下载；ML 节点依赖 GPU 服务器并下载模型权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- setup 交互式向导一键安装 Docker、NVIDIA 驱动与 Container Toolkit 并部署节点
- 三种部署拓扑：full 单机、network 纯链服务、mlnode 纯 GPU 推理
- 自动检测 GPU 架构并计算最优 TP/PP，按显存过滤可运行的治理模型
- ml-node 与 govmodel 子命令管理链上注册、PoC 权重与抵押

## 适用场景

- 在 GPU 服务器上快速部署 Gonka 网络的 ML 推理节点
- 多服务器环境下分别部署网络节点并远程接入 ML 节点
- 通过统一命令查看节点健康状态并执行滚动更新

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: One-command CLI for deploying GPU-accelerated Gonka AI inference nodes. Auto-detects GPUs, configures NVIDIA runtime
> L63: Runs the vLLM inference engine on a dedicated GPU server. Connects to a remote network node.

## 星数曲线

```mermaid
xychart-beta
    title "inc4/gonka-nop 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-24 23 → 2026-12-23 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `866cb8c4fd5e` · [字段定义](../../DATASET.md)*
