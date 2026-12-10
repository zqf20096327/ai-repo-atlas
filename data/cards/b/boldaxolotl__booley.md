# boldaxolotl/booley

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/boldaxolotl/booley) · 组织维护

**面向 RTL 设计与验证的开源 Agent 开发环境**

Booley 将 agentic 工作流与确定性 EDA 检查结合，用于 RTL 设计与验证：为编码 Agent 提供仿真、综合、lint、FPGA 构建等统一命令，配以波形查询、变异测试与独立 Reviewer Agent 的二重审查。每个 Agent 在容器沙箱中运行，网络仅限 LLM provider；多 Agent 并行时各自使用独立 git worktree。内置基于 FuseSoC 的测试化配方，直接从工具报告读取指标，并按 area/timing/coverage 等限制度量每次提交。要求 Python 3.11+、Docker 与 Claude Code 或 Codex CLI，仅支持 Windows 与 Linux。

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

- 每 Agent 容器沙箱隔离，网络仅限 LLM provider
- 多 Agent 并行，各自独立 git worktree 与分支
- 内置 FuseSoC 配方，从工具报告直接读取指标
- 变异测试与独立 Reviewer Agent 复查

## 适用场景

- 在沙箱中让 Agent 并行处理 RTL 设计任务
- 对仿真、综合、lint 用统一命令驱动不同 EDA 工具
- 按 area/timing/coverage 指标度量每次设计变更
- 用变异测试评估 testbench 的检出能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Booley combines the speed of agentic workflows with strict, deterministic EDA
> L3: **The open-source Agentic Development Environment (ADE) for RTL design and verification**

## 星数曲线

```mermaid
xychart-beta
    title "boldaxolotl/booley 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-12-09", "2026-12-10"]
    y-axis "stars" 24 --> 34
    line [25, 26, 27, 28, 31, 33]
```

2026-11-11 25 → 2026-12-10 33（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `eb88db8125a5` · [字段定义](../../DATASET.md)*
