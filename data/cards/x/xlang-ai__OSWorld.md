# xlang-ai/OSWorld

⭐ 3,298 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/xlang-ai/OSWorld) · [官网](https://os-world.github.io) · 组织维护

**面向研究者的多模态 Agent 真实计算机环境基准**

OSWorld 是一个评测多模态 Agent 在真实计算机环境中完成开放任务表现的基准（NeurIPS 2024 论文配套），提供可运行的环境与任务集，覆盖 Office、日常、专业类任务并按域统计成功率。环境支持 VMware/VirtualBox、Docker（需 KVM）、Modal、Daytona、AWS 等多种 provider 托管虚拟机，附基线 Agent 运行脚本、结果统计工具、手动任务检查工具；公开评测需与维护方预约运行。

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

- 多 provider 托管：VMware/VirtualBox、Docker(KVM)、Modal、Daytona、AWS
- 结果输出按域/类别成功率与总分，支持并行评测
- 提供基线 Agent（如 GPT-4o 截图设定）与手动任务检查工具
- OSWorld-Verified 更新：AWS 并行化可缩短评测至 1 小时内

## 适用场景

- 在真实桌面环境中评测我的多模态 Agent 完成任务的成功率
- 用 Docker/AWS 并行跑大规模基准评测
- 手动检查和验证特定任务的环境与指标

## 场景标签

`模型评测` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: - 2025-07-28: Introducing **OSWorld-Verified**! We have made major updates, fixed several issues reported by the co
> L137: ## 🧪 Experiments
> L226: ## Evaluation

## 星数曲线

```mermaid
xychart-beta
    title "xlang-ai/OSWorld 星数(近 20 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 3256 --> 3300
    line [3259, 3260, 3262, 3263, 3266, 3267, 3270, 3272, 3273, 3277, 3278, 3279, 3282, 3284, 3286, 3287, 3290, 3291, 3296, 3297]
```

2026-11-13 3,259 → 2026-12-12 3,297（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `45899048d2c8` · [字段定义](../../DATASET.md)*
