# xlang-ai/OSWorld

⭐ 3,339 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/xlang-ai/OSWorld) · [官网](https://os-world.github.io) · 组织维护

**多模态计算机操控 Agent 的基准测试环境**

OSWorld 提供一个用于评估多模态 Agent 在真实计算机环境中执行开放式任务的基准：以 Ubuntu/Windows 虚拟机作为被测桌面环境，Agent 通过截图、无障碍树等读取状态并以 PyAutoGUI 等方式执行动作，框架负责任务初始化、执行与结果核验。支持多种运行后端：VMware/VirtualBox、Docker（含 QEMU 容器）、Modal、Daytona、AWS 并行评估。以 Python 包 desktop-env 发布，附任务文件缓存预下载机制与按后端划分的安装指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 369 类真实计算机环境任务的多模态 Agent 基准（NeurIPS 2024）
- 支持 VMware/VirtualBox、Docker、Modal、Daytona、AWS 多种运行后端
- 提供 pip 包 desktop-env 与任务文件缓存预下载
- AWS Host-Client 架构支持大规模并行评估

## 适用场景

- 评测我的 GUI/多模态 Agent 在真实桌面任务上的完成率
- 在 AWS 上并行跑大规模基准评估
- 为计算机操控 Agent 研究复现论文结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L51: 1. First, clone this repository and `cd` into it. Then, install the dependencies listed in `requirements.txt`. It i
> L100: Add the following arguments when initializing `DesktopEnv`:
> L110: Modal runs OSWorld with VM Sandboxes. Install the SDK, get started and authenticate with `modal setup`, follow the

## 星数曲线

```mermaid
xychart-beta
    title "xlang-ai/OSWorld 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3272 --> 3345
    line [3278, 3279, 3282, 3284, 3286, 3287, 3290, 3291, 3296, 3297, 3298, 3297, 3303, 3309, 3316, 3318, 3321, 3324, 3329, 3332, 3338, 3339]
```

2026-11-27 3,278 → 2026-12-26 3,339（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9af558dc72f6` · [字段定义](../../DATASET.md)*
