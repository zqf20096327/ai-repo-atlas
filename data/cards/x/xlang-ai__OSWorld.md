# xlang-ai/OSWorld

⭐ 3,296 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/xlang-ai/OSWorld) · [官网](https://os-world.github.io) · 组织维护

**面向研究者的多模态计算机操控 Agent 基准环境**

NeurIPS 2024 发布的基准测试：在真实计算机环境（Ubuntu/Windows 虚拟机）中评测多模态 Agent 完成开放式任务的能力，覆盖 Office、Daily、Professional 等类别的任务集，输出按域成功率与总分。环境通过 VMware/VirtualBox、Docker（KVM）、Modal、Daytona、AWS 等多种 provider 托管虚拟机，提供 quickstart 脚本、GPT-4o 截图设定的基线 Agent、手动任务核查工具与公开 verified leaderboard 流程。运行需配置虚拟化平台或云沙箱，部分任务需 Google 账号 OAuth 与代理配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider 虚拟机托管：VMware/VirtualBox、Docker、Modal、Daytona、AWS
- 提供 GPT-4o 纯截图设定的基线 Agent 与并行评测脚本
- 手动任务核查工具：截图/视频记录执行过程并核验指标
- OSWorld-Verified 更新：AWS 并行评测可缩短至 1 小时内

## 适用场景

- 在真实桌面环境中评测自己实现的多模态 Agent
- 申请进入 verified leaderboard 公示评测结果
- 手动核查具体基准任务的正确性与指标

## 场景标签

`模型评测` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: - 2025-07-28: Introducing **OSWorld-Verified**! We have made major updates, fixed several issues reported by the co
> L137: ## 🧪 Experiments
> L224: Correctly implement the agent interface and import your customized version in the `run.py` (for single-threaded ex

## 星数曲线

```mermaid
xychart-beta
    title "xlang-ai/OSWorld 星数(近 21 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3255 --> 3299
    line [3258, 3259, 3260, 3262, 3263, 3266, 3267, 3270, 3272, 3273, 3277, 3278, 3279, 3282, 3284, 3286, 3287, 3290, 3291, 3296, 3296]
```

2026-11-12 3,258 → 2026-12-11 3,296（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d42e7d52555f` · [字段定义](../../DATASET.md)*
