# The-Geek-Freaks/smartphone-llm-cluster

⭐ 3 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/The-Geek-Freaks/smartphone-llm-cluster) · [官网](https://thegeekfreaks.de) · 个人维护

**把九台旧安卓手机组成 Wi-Fi LLM 集群的推理装置方案**

在无 root、仅用 Wi-Fi 的条件下，将多台 Android 手机组织为一套 LLM 推理机架：装不进单机的模型按层拆分到多台手机，装得下的模型以整份副本挂在负载均衡之后。控制器用 Python 标准库实现，经无线 adb 管理手机，附带实时仪表盘、层规划器、DistAI 应用补丁、AI agent 接口，以及全部基准数据的测量工具与原始日志。需 Linux 控制主机与至少两台 4GB 内存手机；自述速度无法与显卡相比，且整套系统无任何鉴权，须置于可信内网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型按层拆分跨手机运行，或以副本加负载均衡提升吞吐
- 仪表盘自动处理保活、发热摘除、副本自愈等运维规则
- 控制器仅用 Python 3.11 标准库，463 个离线测试
- 提供 AI agent 接口，agent 可无人值守操作集群

## 适用场景

- 用抽屉里的旧手机跑起一个本地 LLM 集群
- 动手学习分布式推理的分层与副本机制
- 给家庭内网搭建一个无需 GPU 的推理机架

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: **Nine Android phones from the drawer, run as one LLM cluster over Wi-Fi. No
> L98: - **Between them**: wireless adb for control, plain HTTP on the home network

## 星数曲线

```mermaid
xychart-beta
    title "The-Geek-Freaks/smartphone-llm-cluster 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e3435094e7a4` · [字段定义](../../DATASET.md)*
