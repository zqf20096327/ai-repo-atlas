# GaryYang12345/GUI-HARVEST

⭐ 52 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/GaryYang12345/GUI-HARVEST) · [官网](https://arxiv.org/abs/2610.00948) · 组织维护

**自动进化 GUI agent 可执行 harness 的研究框架（模型冻结）**

ICLR 2027 论文的官方实现：保持底层模型冻结，通过分析重复 GUI rollout 识别复现的失败模式，由 Evidence Analyst、Cross-task Clusterer、Harness Engineer、Validator 等角色对 harness 的提示词、记忆、工具接口或执行逻辑提出并验证编辑，仅在通过固定性能与行为门控（ΔSearch≥0、ΔValidation≥0、行为预测与 L0/L1 检查）时保留修改。命令行工具形式提供，不自带 benchmark 或 harness，需从各自仓库安装 OSWorld 与种子 harness（如 Agent S3），并配置模型 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 证据驱动的 harness 编辑流程：分析失败→提出编辑→门控验证→晋升或回滚
- Search/Validation/Test 三段式协议，Test 集在优化结束前密封（361 任务划分）
- Engineer 支持本地 coding agent、外部命令或受限 API 循环三种后端
- 配置由 gui-harvest.toml 驱动，CLI status 显示当前状态与下一步

## 适用场景

- 在 OSWorld 任务套件上自动改进自研 GUI agent 的 harness
- 研究模型冻结条件下 harness 层面的自我改进方法
- 复现论文中 Search/Validation/Test 协议的评测实验

## 场景标签

`GUI 自动化` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L7: This repository contains the official implementation of **GUI-HARVEST**, a
> L8: framework for automatically improving the executable harness of a GUI agent
> L39: GUI-HARVEST does not bundle a benchmark or a harness. Install OSWorld and a seed

## 星数曲线

```mermaid
xychart-beta
    title "GaryYang12345/GUI-HARVEST 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 37 --> 53
    line [38, 39, 40, 42, 43, 44, 45, 46, 48, 49, 50, 51, 52, 52]
```

2026-12-03 38 → 2027-01-01 52（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b6fdb70e62e7` · [字段定义](../../DATASET.md)*
