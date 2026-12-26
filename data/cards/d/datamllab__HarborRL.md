# datamllab/HarborRL

⭐ 615 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/datamllab/HarborRL) · [官网](https://datamllab.github.io/HarborRL/) · 组织维护 · 中文 README

**训练工具调用型 agent 的轻量级强化学习框架**

HarborRL 将模型服务、轨迹生成、工具执行、验证器奖励与策略更新整合为一条可复现流水线，用于在沙箱化可验证任务上做 agent 强化学习训练。支持模型×算法×任务×harness 四个维度的组合：Qwen/GLM 基座模型、GRPO/DAPO 算法、200+ Harbor 格式任务、40+ harness 框架。默认 CPU 安装无需 CUDA、Docker、模型权重或集群账户；提供 CLI、YAML 配置与本地 Web 控制台两种使用方式，训练命令支持四维度速记组合或完整 YAML 定义。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型×算法×任务×harness 四维度可组合的训练配置
- 200+ Harbor 格式沙箱任务与 40+ harness 框架（Claude Code、Codex、LangGraph、SWE-agent 等）
- GRPO 与 DAPO 算法，统一在共享 Slime 流水线上
- uv 锁定的 CPU 开发环境安装，本地 Web 控制台与离线配置向导

## 适用场景

- 在 Terminal-Bench、SWE-Bench 等可验证任务上训练工具调用 agent
- 用 GRPO/DAPO 对 Qwen、GLM 基座模型做强化学习
- 通过 CLI 或 Web 控制台完成配置、验证、dry-run 与训练启动

## 场景标签

`强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L30: HarborRL is a lightweight framework for training tool-using agents on verifiable, sandboxed tasks. It makes model s
> L32: HarborRL supports flexible combinations of **Models × Algorithms × Tasks × Harnesses (MATH)**:

## 星数曲线

```mermaid
xychart-beta
    title "datamllab/HarborRL 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 304 --> 643
    line [332, 343, 354, 361, 373, 388, 402, 410, 423, 432, 447, 468, 472, 479, 485, 492, 506, 513, 531, 540, 552, 559, 568, 582, 596, 603, 615]
```

2026-11-27 332 → 2026-12-26 615（+283）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `248f8944be9b` · [字段定义](../../DATASET.md)*
