# SkyG-Org/Looprails

⭐ 5 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/SkyG-Org/Looprails) · [官网](https://skyg-org.github.io/Looprails/) · 组织维护

**把 agent 工作流固化为可执行流程文件的工具：强制检查、断点续跑**

Looprails 将 agent 技能从『模型自行遵循的指令文件』转为『由程序执行的控制化工作流文件』：文件定义步骤顺序、必须通过的命令、修复循环次数上限与何时转交人工，agent 负责其中的判断性工作（写代码、评审、解读结果）。一个文件支持四种运行方式：终端、浏览器、程序经 JSON lines 调用、agent 经 MCP 工具调用。运行记录已完成步骤，中断后可从停止处继续；提供可选的 operator 观察并调查失败项。文件规范面向人与 agent 可读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工作流结构由程序执行，强制每项检查，防止 agent 跳步
- 记录运行进度，中断的任务可从停止处恢复
- 一个文件四种运行方式：终端 / 浏览器 / JSON lines / MCP 工具
- 文件规范面向人类与 agent 可读

## 适用场景

- 让 agent 执行长任务时不跳过检查步骤
- 减少人工看护 CI 与失败检查的排查
- 为 agent 定义带循环上限与人工转交点的流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Looprails are what skills should have always been. A **controlled workflow process** that confines agents to what t
> L20: One file runs four ways: in a terminal, in a browser, from a program over JSON lines, or from an agent through MCP 

## 星数曲线

```mermaid
xychart-beta
    title "SkyG-Org/Looprails 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-20"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-16 4 → 2026-12-20 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `5f19e4d3cff6` · [字段定义](../../DATASET.md)*
