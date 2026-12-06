# awslabs/AutoHelix

⭐ 39 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/awslabs/AutoHelix) · 组织维护

**用协议文件驱动 coding agent 自动迭代优化代码的框架**

AutoHelix 以一个协议配置文件定义目标、可修改范围、通过门槛（测试、类型检查、指标）与观测项，让 Claude Code、Codex 或 OpenCode 在代码的私有副本上迭代尝试，由外部检查决定取舍；每次尝试的 prompt、diff、指标、成本均记录在文件与 web 视图中，支持运行中查看、中断续跑与多模型对比。以 pip 安装的 CLI 提供，含 stop 条件、agent 评审、并行 group 与可选 Docker 沙箱；README 提醒弱检查可能被 reward hacking 绕过，普通副本并非安全沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 协议文件定义目标、scope、gates、observations 与 stop 条件
- 每次迭代在干净副本上运行并通过外部检查裁决，记录全部尝试
- 运行状态全部存于文件，支持 watch/resume/compare 与 web 视图
- 支持 agent 评审门、hint 中途注入、并行 group 与可选 Docker 沙箱

## 适用场景

- 让 agent 在预算内持续优化代码性能并以基准指标验收
- 用带评审 agent 的门槛批量完成规格清单中的任务
- 对比多个模型在同一协议下跑同一任务的结果与成本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9:  works with Claude Code · Codex · OpenCode
> L54: A protocol is a config file that consists of four main parts:

## 星数曲线

```mermaid
xychart-beta
    title "awslabs/AutoHelix 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-14", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-06"]
    y-axis "stars" 31 --> 40
    line [32, 33, 34, 35, 36, 37, 38, 39, 39]
```

2026-11-06 32 → 2026-12-06 39（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8be2abf9ded8` · [字段定义](../../DATASET.md)*
