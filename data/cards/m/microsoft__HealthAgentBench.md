# microsoft/HealthAgentBench

⭐ 71 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/microsoft/HealthAgentBench) · 组织维护

**面向研究者的健康任务 agent 终端基准套件（75 任务）**

微软发布的终端式基准套件，用于在真实健康任务上评测编码类 agent：每个任务将 agent 置于终端环境，需检查数据、使用工具并解决临床/生物医学问题，由任务专属验证器打分（0/1 奖励）。含九类共 75 个任务（X 光报告修正、病理切片选择、CT 异常分类、EHR 质量审计、生存预测、MRI QA 等），基于 Harbor 框架运行，需 Python >=3.12 与 uv 安装，部分任务需申请 MIMIC、CT-RATE、MRNet 等门控数据集凭据；网络以允许清单限制为仅模型 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九类 75 个健康任务，任务专属验证器自动评分
- 基于 Harbor 0.23.0 运行评测，支持并行与多次尝试
- 网络允许清单限制 agent 仅访问模型 API、禁止浏览网页
- 支持 Claude Code、Codex 等多个被评测 agent，可配置第三方 API 端点

## 适用场景

- 评测不同编码 agent 在临床任务上的成功率与成本
- 复现论文中六个前沿 agent 的 75 任务结果
- 为新增 agent 扩展 Harbor 支持的评测任务

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L36: **HealthAgentBench** is a terminal-based benchmark suite for evaluating agents on
> L184: This project uses Harbor as the terminal-task execution and evaluation substrate. Harbor provides a consistent tri
> L49: HealthAgentBench currently ships **nine** task categories:

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/HealthAgentBench 星数(近 9 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-18", "2026-11-26", "2026-11-29"]
    y-axis "stars" 60 --> 72
    line [61, 62, 63, 61, 64, 67, 69, 71, 71]
```

2026-10-26 61 → 2026-11-29 71（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9aafdba9b785` · [字段定义](../../DATASET.md)*
