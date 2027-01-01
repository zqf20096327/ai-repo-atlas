# boldaxolotl/booley

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/boldaxolotl/booley) · 组织维护

**面向 RTL 设计与验证的开源 Agentic 开发环境**

Booley 是面向 RTL（SystemVerilog/Verilog）设计与验证的 Agentic 开发环境：Agent 在沙箱容器中运行（仅访问项目与 LLM 提供商），通过 Web UI 编排多个 Claude Code / Codex agent 并行工作（各自独立 git worktree）。统一封装仿真、综合、lint、FPGA 构建等 EDA 工具命令（基于 FuseSoC），从工具报告读取设计指标而非依赖 agent 总结；提供内存感知调度、波形查询、变异测试与独立 AI 审查。通过 pipx 安装，需 Python 3.11+、Git、Docker；支持 Windows/Linux，不支持 macOS。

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

- 沙箱容器运行 agent，网络访问限定为 LLM 提供商
- 统一命令封装 EDA 工具（Verilator、Icarus、Yosys、OpenROAD、Vivado 等），指标取自工具报告
- 多 agent 并行，各自 git worktree 与分支
- 波形查询、变异测试与内存感知调度

## 适用场景

- 让 agent 在沙箱中无人值守完成长时仿真/综合任务
- 用统一命令对 RTL 运行仿真、lint、综合与 FPGA 构建
- 为测试 bench 建立变异分数目标并让 agent 改进
- 对 area/timing/coverage 等指标设限并按 commit 出报告

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: Booley combines the speed of agentic workflows with strict, deterministic EDA
> L31: - **Many agents at once.** Run several Claude Code and Codex agents side by side

## 星数曲线

```mermaid
xychart-beta
    title "boldaxolotl/booley 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-31", "2027-01-01"]
    y-axis "stars" 27 --> 38
    line [28, 31, 33, 34, 35, 36, 37, 37]
```

2026-12-03 28 → 2027-01-01 37（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c853a3828361` · [字段定义](../../DATASET.md)*
