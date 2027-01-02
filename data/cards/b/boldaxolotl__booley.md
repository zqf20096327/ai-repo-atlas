# boldaxolotl/booley

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/boldaxolotl/booley) · 组织维护

**面向 RTL 设计与验证的开源智能体开发环境**

Booley 将智能体工作流与确定性 EDA 检查结合：智能体在容器沙箱中运行，仅可访问项目目录和 LLM 提供方；用户通过浏览器 UI 编排多个 Claude Code/Codex 智能体，各自在独立 git worktree 工作。内置调度器按内存占用安排仿真/综合任务；设计指标（面积、时序、覆盖率、lint、变异分数）从 EDA 工具报告读取而非智能体总结。基于 FuseSoC 封装统一命令。支持 Windows 与 Linux，需 Python 3.11+、Git、Docker。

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

- 容器沙箱运行智能体，网络访问仅限 LLM 提供方
- 多智能体并行，各在独立 git worktree 与分支
- 指标从 EDA 工具报告直接读取，支持设定阈值判定
- 波形查询与变异测试为智能体提供可量化反馈

## 适用场景

- 用智能体辅助编写和验证 SystemVerilog/Verilog 设计
- 在沙箱中让多个智能体并行完成 RTL 任务
- 以面积/时序/覆盖率等指标约束提交的硬件改动
- 浏览器里试用 RISC-V 核上的示例项目

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L11: Booley combines the speed of agentic workflows with strict, deterministic EDA
> L32: - **Many agents at once.** Run several Claude Code and Codex agents side by side

## 星数曲线

```mermaid
xychart-beta
    title "boldaxolotl/booley 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-31", "2027-01-02"]
    y-axis "stars" 27 --> 38
    line [28, 31, 33, 34, 35, 36, 37, 37]
```

2026-12-04 28 → 2027-01-02 37（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `11d6d5d8683f` · [字段定义](../../DATASET.md)*
