# eclypse-org/flypse

⭐ 26 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/eclypse-org/flypse) · [官网](https://flypse.readthedocs.io) · 组织维护

**云边连续体联邦学习实验仿真库**

FLYPSE 是一个 Python 库，用于在云边连续体上实验联邦学习：用户编写各参与实体的行为，以任意拓扑连接它们，并放置到基于 ECLYPSE 的基础设施上，观察数据异构、设备与链路变化下的学习行为。核心机制包括分离联邦图与基础设施图、按消息大小真实计费通信延迟、以 numpy 向量交换任意框架的模型、可组合的选择/筛选/加权/聚合/优化策略，实验由种子保证可复现。要求 Python >=3.11,<3.15，通过 PyPI 安装。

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

- 无 round 循环与角色的实体 `step` 编程模型，任意拓扑连接
- 通信按消息大小经过每跳的延迟、带宽与处理时间真实计费
- 策略模块可组合：krum、bulyan、Byzantine-robust 聚合等
- 实验与数据、系统、实体均由种子保证可复现

## 适用场景

- 在真实网络延迟与带宽约束下评估联邦学习协议
- 模拟标签偏斜/数量偏斜等非 IID 数据划分下的训练
- 测试层级联邦、去中心化环形联邦等拓扑结构
- 研究掉队者（stragglers）与链路退化对联邦的影响

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: **FLYPSE** is a Python library for experimenting with federated learning on the cloud–edge continuum. Write what eac
> L11: FLYPSE is designed for researchers and developers evaluating federated protocols under realistic systems: synchrono

## 星数曲线

```mermaid
xychart-beta
    title "eclypse-org/flypse 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-22 26 → 2026-12-21 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2dbf9fb294a1` · [字段定义](../../DATASET.md)*
