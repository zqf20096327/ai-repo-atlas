# ktruby-oss/DDLSim-Lab

⭐ 21 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ktruby-oss/DDLSim-Lab) · [官网](https://ktruby-oss.github.io/DDLSIM/) · 个人维护

**面向系统与安全研究的裸金属分布式仿真实验环境**

DDLSim-Lab 是一个开源科研项目，基于裸金属节点构建分布式仿真环境，用于云与裸金属环境下的性能评估、可复现实验与网络安全训练。它提供网络仿真引擎（模拟延迟、抖动、丢包、链路故障）、网络安全靶场生成器、Kubernetes 基准测试套件、可复现实验流水线以及 Prometheus/Grafana 实时观测能力。README 说明其必须在裸金属基础设施上运行以保证测量保真度，安装通过 git clone 获取源码后以 Python 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网络仿真引擎：模拟 WAN 特征、丢包、延迟与抖动
- 网络安全靶场生成器：自动生成隔离可扩展的训练环境
- 云与裸金属对比工具：自动化供给、配置与性能测量
- 内置 Prometheus 导出器与 Grafana 仪表盘实时观测

## 适用场景

- 在受控条件下测试共识协议与分布式数据库
- 搭建红队/蓝队攻防训练环境
- 评估 MPI 应用与 AI 训练负载的性能
- 做 Kubernetes 基准测试与优化实验

## 场景标签

`网络安全` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L25: ### Distributed Simulation Environment for Systems Research
> L29: DDLSim-Lab is an open-source research project that provides a distributed simulation environment using bare metal n
> L63: - **Bare-metal simulation framework** – A lightweight, high-fidelity simulator for deploying and managing experimen

## 星数曲线

```mermaid
xychart-beta
    title "ktruby-oss/DDLSim-Lab 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-23", "2026-12-25"]
    y-axis "stars" 13 --> 22
    line [14, 17, 19, 20, 21, 20, 21, 20, 21, 21]
```

2026-11-26 14 → 2026-12-25 21（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `f7af4bc1c588` · [字段定义](../../DATASET.md)*
