# boldaxolotl/booley

⭐ 36 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/boldaxolotl/booley) · 组织维护

**面向 RTL 设计与验证的开源 Agentic 开发环境**

Booley 为 RTL 设计与验证提供代理化开发环境：代理在容器沙箱中运行、网络仅限 LLM 提供商，通过统一命令调度仿真、综合、lint、FPGA 构建（基于 FuseSoC），指标从 EDA 工具报告直接读取；内置按内存学习的调度器、波形查询、突变测试与独立 AI 审查者。支持多个 Claude Code/Codex 代理并行，各自在独立 git worktree 工作。仅支持 Windows/Linux，需 Python 3.11+、Git、Docker。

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

- 容器沙箱运行代理，网络访问限制为 LLM 提供商
- 统一命令封装仿真/综合/lint/FPGA 构建（基于 FuseSoC）
- 内存感知调度器并行启动多个 EDA 任务
- 突变测试与设计指标限额检查

## 适用场景

- 让多个 AI 代理并行完成 RTL 编写与验证任务
- 为代理提供统一的 EDA 工具命令与指标报告
- 用突变测试量化测试 bench 的覆盖能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Booley combines the speed of agentic workflows with strict, deterministic EDA
> L31: - **Many agents at once.** Run several Claude Code and Codex agents side by side
> L88: or Verilog designs. It needs Python 3.11+, Git, Docker, a Claude Code or Codex

## 星数曲线

```mermaid
xychart-beta
    title "boldaxolotl/booley 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 27 --> 37
    line [28, 31, 33, 34, 35, 36, 36]
```

2026-11-25 28 → 2026-12-24 36（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9d8f4d214b63` · [字段定义](../../DATASET.md)*
