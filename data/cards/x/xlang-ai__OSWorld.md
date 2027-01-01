# xlang-ai/OSWorld

⭐ 3,349 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/xlang-ai/OSWorld) · [官网](https://os-world.github.io) · 组织维护

**为多模态 agent 提供真实计算机环境中的任务评测基准**

OSWorld 是一个面向多模态 agent 的基准与评测环境：在真实操作系统桌面（Ubuntu/Windows 虚拟机）中执行开放式任务，通过截图、右键操作、accessibility tree 等方式与 agent 交互并检查结果。环境以 Python 包 desktop-env 提供，Python ≥ 3.10。宿主平台支持 VMware/VirtualBox、Docker（QEMU 容器，建议 KVM）、Modal、Daytona、E2B 沙箱与 AWS 并行评测；Apple silicon 需 VMware Fusion 与 ARM Ubuntu guest，Windows 镜像仅 x86-64。提供任务文件缓存预下载机制。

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

- 在真实 OS 虚拟机中运行开放式任务并验证完成情况
- 多运行时：VMware/VirtualBox、Docker(KVM)、Modal、Daytona、E2B、AWS 并行评测
- 任务文件缓存可按 guest OS 预下载
- 提供 paper、文档、数据与 Data Viewer

## 适用场景

- 评测我的多模态 agent 在真实桌面环境中的任务完成率
- 在 AWS 上并行化加速大规模评测
- 无图形界面的服务器上用 Docker 运行环境

## 场景标签

`模型评测` `多模态` · 领域:评测与运维

## 证据(README 行号)

> L29: - 2025-07-28: Introducing **OSWorld-Verified**! We have made major updates, fixed several issues reported by the co
> L51: 1. First, clone this repository and `cd` into it. Then, install the dependencies listed in `requirements.txt`. It i
> L100: Add the following arguments when initializing `DesktopEnv`:

## 星数曲线

```mermaid
xychart-beta
    title "xlang-ai/OSWorld 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3276 --> 3355
    line [3282, 3284, 3286, 3287, 3290, 3291, 3296, 3297, 3298, 3297, 3303, 3309, 3316, 3318, 3321, 3324, 3329, 3332, 3338, 3339, 3341, 3347, 3348, 3349]
```

2026-12-03 3,282 → 2027-01-01 3,349（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `df6f98c905b5` · [字段定义](../../DATASET.md)*
