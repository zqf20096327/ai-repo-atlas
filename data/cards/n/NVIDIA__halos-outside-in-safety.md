# NVIDIA/halos-outside-in-safety

⭐ 87 · C++ · Apache-2.0 · 推送 2026-11-13 · [GitHub](https://github.com/NVIDIA/halos-outside-in-safety) · 组织维护

**开发者参考架构：用外部摄像头与 AI 感知实时控制机器人安全行为**

NVIDIA Halos for Robotics 下的开源参考架构，由三部分组成：AI 感知后端（基于 Metropolis VSS Blueprint，可替换）、Safety Core 安全引擎（事件集成、决策与通信，CMake 构建）、闭环测试框架（Isaac Sim 的 SIL/HIL）。摄像头采集画面→AI 感知发布检测事件→Safety Core 输出如 MUTE/UNMUTE 的安全决策，参考场景为仓库自动装车。提供 base/sil/hil 三种 profile，通过 Docker Compose、agent skill 或 NVIDIA Brev 云端部署。声明为原型与评估用途，生产安全系统需自备认证安全层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三大支柱：AI 感知（VSS Blueprint 可替换）、Safety Core 决策引擎、SIL/HIL 闭环测试
- base/sil/hil 三种部署 profile，支持 x86 与 IGX Thor
- 三种部署途径：agent skill、NVIDIA Brev Launchable 笔记本、Docker Compose
- 事件流架构：感知发布检测事件，Safety Core 消费并输出决策

## 适用场景

- 在仓库装卸场景实时监测工人与自主叉车的安全状态
- 借助 Isaac Sim 闭环环境原型化与测试安全决策逻辑
- 为机器人安全系统集成外部基础设施摄像头的感知能力

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L11: NVIDIA Halos Outside-In Safety Blueprint is a reference architecture for building safety agents and part of NVIDIA 
> L13: NVIDIA Halos Outside-In Safety Blueprint extends robot perception beyond onboard sensors by using external infrastr
> L22: 1. **AI Perception**: a perception backend with NVIDIA Metropolis Blueprint for video search and summarization (swa

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/halos-outside-in-safety 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-29", "2026-11-30"]
    y-axis "stars" 78 --> 88
    line [79, 80, 79, 82, 83, 84, 85, 86, 87, 87]
```

2026-10-27 79 → 2026-11-30 87（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `fb465ca8d874` · [字段定义](../../DATASET.md)*
