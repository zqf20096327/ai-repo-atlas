# datamllab/HarborRL

⭐ 679 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/datamllab/HarborRL) · [官网](https://datamllab.github.io/HarborRL/) · 组织维护 · 中文 README

**给研究者的工具使用智能体强化学习训练框架**

HarborRL 是一个轻量的智能体强化学习训练框架，将模型服务、轨迹生成、工具执行、验证器奖励与策略更新整合为可复现流水线，围绕 Models×Algorithms×Tasks×Harnesses（MATH）组织训练。CPU 环境即可完成安装、数据导入、奖励测试与 dry-run 计划预览，无需 CUDA、Docker、模型权重或后端栈；原生训练需另行 bootstrap 后端。提供 CLI、本地 Web 控制台、离线配置向导，支持 Hub 部署模式与多节点 GPU 拓扑校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 围绕 Models×Algorithms×Tasks×Harnesses 组织训练，Harbor 生态含 200+ 任务与 40+ harness
- CPU 开发环境无需 CUDA、Docker、模型权重、Slime、Megatron-LM 或 SGLang
- 支持 GRPO/DAPO 等算法、Slime 共享流水线与 checkpoint 保留续训
- 提供 CLI 与本地 Web 控制台及离线配置向导

## 适用场景

- 在可验证的沙箱任务上训练工具使用型智能体
- 用 CPU dry-run 预览与校验训练配置后再启动 GPU 训练
- 在单向防火墙集群中通过 Hub 模式拉取任务进行训练

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L46: HarborRL is a lightweight framework for training tool-using agents on verifiable, sandboxed tasks. It makes model s
> L50: - The native registry covers Qwen (`qwen`), GRPO (`grpo`), the `native_harbor` and `harbor_jsonl` task providers, a
> L66: Use Python 3.10 or newer. Runtime dependencies, development dependencies, and the `harborrl` command are locked by 

## 星数曲线

```mermaid
xychart-beta
    title "datamllab/HarborRL 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 375 --> 706
    line [402, 410, 423, 432, 447, 468, 472, 479, 485, 492, 506, 513, 531, 540, 552, 559, 568, 582, 596, 603, 615, 626, 634, 655, 666, 679, 679]
```

2026-12-04 402 → 2027-01-02 679（+277）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `768f6c246d7d` · [字段定义](../../DATASET.md)*
