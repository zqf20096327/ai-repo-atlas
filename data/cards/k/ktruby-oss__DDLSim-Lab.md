# ktruby-oss/DDLSim-Lab

⭐ 21 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ktruby-oss/DDLSim-Lab) · [官网](https://ktruby-oss.github.io/DDLSIM/) · 个人维护

**分布式深度学习训练仿真环境：在裸金属节点上做系统研究**

面向系统研究的开源仿真平台，用裸金属节点模拟分布式深度学习训练，涵盖网络延迟、抖动、丢包与链路故障的仿真，支持云与裸金属的对比评测、Kubernetes 基准测试、容器隔离研究及网络安全攻防训练环境生成。要求部署在裸金属基础设施上以避免虚拟化噪声，内置 Prometheus/Grafana 可观测组件与版本化实验配置以保证可复现，通过 git clone 获取后用 Python 运行。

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

- 模拟 WAN 延迟、抖动、丢包与链路故障的网络仿真引擎
- 支持 Kubernetes 基准套件与容器安全隔离研究
- 内置 Prometheus 导出器与 Grafana 面板的实时指标
- 自动化安全训练靶场生成器

## 适用场景

- 在无昂贵物理测试床时复现分布式训练性能实验
- 对比云环境与裸金属环境下的工作负载表现
- 搭建红蓝队对抗的网络安全训练环境
- 评测 MPI 应用与 AI 训练等 HPC 负载

## 场景标签

`网络安全` `MLOps` · 领域:学习与行业

## 证据(README 行号)

> L23: ### Distributed Simulation Environment for Systems Research
> L27: DDLSim-Lab is an open-source research project that provides a distributed simulation environment using bare metal n
> L31: ## Why Bare-Metal is Required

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `61851ad5f8ff` · [字段定义](../../DATASET.md)*
