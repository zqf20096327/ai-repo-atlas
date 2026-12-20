# boldaxolotl/booley

⭐ 36 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/boldaxolotl/booley) · 组织维护

**给 RTL 硬件设计的开源 Agent 开发环境**

Booley 是面向 RTL 设计与验证的 Agentic Development Environment：将编码 agent 沙箱化（Docker 容器，仅放行 LLM provider 网络访问），统一封装 simulate/synthesize/lint/FPGA build 等 EDA 命令，底层基于 FuseSoC 运行 Verilator、Icarus Verilog、Yosys、OpenROAD、Vivado 等工具并直接读取工具报告而非让 agent 解读日志。支持多 agent 并行（git worktree 隔离）、变异测试、指标门限度量与独立 reviewer 审查。通过 pipx 安装，需 Python 3.11+、Docker 与 Claude Code 或 Codex CLI，仅支持 Windows/Linux。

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

- 每 agent 独立容器沙箱，网络仅限 LLM provider
- 基于 FuseSoC 的内置 EDA 配方，直接从工具报告读取数据
- 多 agent 并行：独立 worktree/branch + 内存感知调度器
- 指标门限驱动：area/timing/coverage/mutation score 度量

## 适用场景

- 让 agent 在沙箱中自主编写和验证 SystemVerilog/Verilog 设计
- 多人团队统一 EDA 工具版本并行运行多个 agent
- 对 RTL 提交自动测量 area、timing、coverage 等指标
- 通过变异测试评估 testbench 的检错能力

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The open-source Agentic Development Environment (ADE) for RTL design and verification**
> L10: Booley combines the speed of agentic workflows with strict, deterministic EDA
> L122: or Verilog designs. It needs Python 3.11+, Git, Docker, a Claude Code or Codex

## 星数曲线

```mermaid
xychart-beta
    title "boldaxolotl/booley 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 27 --> 37
    line [28, 31, 33, 34, 35, 36, 36]
```

2026-11-21 28 → 2026-12-20 36（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5dd8cfafbd23` · [字段定义](../../DATASET.md)*
