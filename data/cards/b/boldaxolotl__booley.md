# boldaxolotl/booley

⭐ 36 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/boldaxolotl/booley) · 组织维护

**RTL 设计验证的开源代理开发环境：沙箱编排 AI 代理跑 EDA 流程**

Booley 是面向 RTL 设计与验证的 Agentic Development Environment：在容器沙箱中运行 Claude Code/Codex 等代理，互联网访问仅限 LLM 提供方；通过基于 FuseSoC 的统一命令触发仿真、综合、lint、FPGA 构建，代理可读取工具报告中的数值与波形查询结果。提供浏览器 UI 并行管理多个代理（各自 git worktree）、按内存学习的调度器、面积/时序/覆盖率等指标阈值判定、变异测试，以及独立 LLM 评审者。支持 Windows/Linux，需 Python 3.11+、Git、Docker 与 Claude Code 或 Codex CLI。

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

- 容器沙箱运行代理，网络访问仅限 LLM 提供方
- 基于 FuseSoC 的统一 EDA 命令（仿真/lint/综合/FPGA）并自动读取报告数值
- 多代理并行：浏览器 UI 编排、独立 git worktree、内存感知调度
- 指标阈值判定与变异测试为代理提供可改进的量化目标

## 适用场景

- 让 AI 代理在沙箱中完成 SystemVerilog/Verilog 的仿真与 lint 迭代
- 用面积、时序、覆盖率指标自动把关每次 RTL 提交
- 通过变异测试驱动代理改进 testbench
- 并行运行多个代理分别处理不同硬件设计任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: Booley combines the speed of agentic workflows with strict, deterministic EDA
> L22: - **Sandboxed agents.** Agents run in the Booley Sandbox, a container that sees
> L30: - **Many agents at once.** Run several Claude Code and Codex agents side by side

## 星数曲线

```mermaid
xychart-beta
    title "boldaxolotl/booley 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 27 --> 37
    line [28, 31, 33, 34, 35, 36, 36]
```

2026-11-22 28 → 2026-12-21 36（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b1d0f4f69b98` · [字段定义](../../DATASET.md)*
