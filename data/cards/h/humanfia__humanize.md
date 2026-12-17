# humanfia/humanize

⭐ 531 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/humanfia/humanize) · [官网](https://humanfia.ai/humanize/) · 个人维护

**给 coding agent 调度账户、模型与预算的运行基础设施**

Humanize（hmz）定位为 agent flow 的运行基础设施：flow 是声明向谁问什么的 Python 程序，Humanize 负责调度（nous=harness+账户+模型+effort）、重试与回退、给每个 agent 分配环境（本机/SSH/容器/Slurm 集群）、统一预算记账并保留可恢复与可追踪的记录。自身不附带任何 flow，需从 flowverse 安装或自写。提供 CLI（uv 安装，需 Python 3.13+ 与已登录的 coding agent CLI）与桌面端，另有 hmz web 浏览器界面与 hmz skills 给 agent 注入命令行技能。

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

- 调度多个 nous（harness+账户+模型+effort），支持重试与回退
- 环境可分布到本机、SSH、docker 容器与 Slurm 集群
- 整次运行统一预算控制，运行记录可恢复可追踪
- 通过 hmz skills add 把命令行注入 coding agent 技能

## 适用场景

- 在仓库里用自然语言或 /flow 命令驱动 coding agent 完成任务
- 一个 flow 编排多个 agent 与多台机器并控预算
- 在浏览器中查看本机所有 epic 的运行情况

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: Humanize is infrastructure, not a flow. A flow is a Python program that says what to ask and of
> L35: Humanize CLI needs Python 3.13 or newer, uv, and a coding agent

## 星数曲线

```mermaid
xychart-beta
    title "humanfia/humanize 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 399 --> 543
    line [411, 413, 414, 418, 423, 428, 436, 439, 444, 445, 446, 449, 452, 458, 463, 467, 471, 509, 514, 520, 523, 529, 531]
```

2026-11-18 411 → 2026-12-17 531（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2700c81c6a03` · [字段定义](../../DATASET.md)*
