# humanfia/humanize

⭐ 570 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/humanfia/humanize) · [官网](https://humanfia.ai/humanize/) · 个人维护

**为编码 agent 流程做调度与预算管理的基础设施**

Humanize 定位为运行 agent 流程（flow）的基础设施而非流程本身：将一次请求拆解为多个 nous（harness、账号、模型与 effort 的组合）进行调度，提供带重试与回退的执行环境，可在本机、SSH、容器或集群运行，并对整个运行统一预算与记录以支持恢复和追溯。本产品不自带流程，流程从官方 flowverse 安装或以 Python/任意程序自写，配 hmz.toml 清单。提供 CLI、终端界面、Web 界面与 Python SDK，桌面版支持 macOS 与 Windows（依赖 WSL 2）。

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

- 调度多种 nous 组合（harness/账号/模型/effort），带重试与回退
- 执行环境覆盖本机、SSH、Docker 容器与 Slurm 集群
- 整次运行统一预算（budget.cost）并可恢复与追溯
- CLI、终端界面、Web 界面与 Python SDK 多形态交付

## 适用场景

- 让单个流程长时间驱动多个 coding agent 并行完成大型任务
- 跨多台机器（SSH/容器/Slurm）分配 agent 执行环境
- 对 agent 运行做成本预算控制与运行记录追溯

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Humanize is infrastructure, not a flow. A flow is a program that says what to ask and of
> L37: Humanize CLI needs Python 3.13 or newer, uv, and a coding agent
> L113: Humanize ships no flow: install one from the official

## 星数曲线

```mermaid
xychart-beta
    title "humanfia/humanize 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 453 --> 577
    line [463, 467, 471, 509, 514, 520, 523, 529, 531, 532, 533, 535, 537, 540, 543, 545, 547, 548, 550, 562, 564, 567, 567]
```

2026-12-04 463 → 2027-01-02 567（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f13621d7141f` · [字段定义](../../DATASET.md)*
