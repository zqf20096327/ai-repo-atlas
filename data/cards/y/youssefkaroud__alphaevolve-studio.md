# youssefkaroud/alphaevolve-studio

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/youssefkaroud/alphaevolve-studio) · 个人维护

**本地优先的 AlphaEvolve 风格优化任务编写、校验与评分工作台**

围绕优化运行的本地工作台：通过 task.yaml 脚手架生成任务、校验结构与代码（不执行）、用本地经典求解器（遗传/QAOA 模拟/hybrid）求解声明的 QUBO 系数，并把每次评分连同信任等级记入 provenance ledger。核心机制是 fail-closed 执行门：候选程序执行默认关闭，需可信评分、Docker 对抗隔离、Docker 运行时与官方 runner 四项检查齐备才放行。评分分级排名，可信结果与诊断结果不混排；模型席位的调用需逐次同意。限制：原生 Windows/macOS 不支持，Windows 需 WSL 2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- fail-closed 执行门：四项检查全部通过才允许执行候选代码
- 评分账本按信任等级记录，拒绝混合不同质量的结果
- 本地遗传/QUBO（QAOA 经典态矢量模拟，≤20 变量）求解器
- 无 API key、无外部数据库、无 npm/Maven 安装即可运行核心功能

## 适用场景

- 编写并校验 AlphaEvolve 风格的优化任务而不用执行候选程序
- 在带信任分级的账本中记录和查询求解评分
- 在 Docker 隔离沙箱中受控运行候选代码
- 搭建带对抗隔离与评分核验的本地评测环境

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: Studio is the workbench around an optimization run: it scaffolds tasks, validates
> L31: The gate is the point. `executionAllowed` turns `true` when all four checks
> L97: The `solve` command optimizes coefficients declared in `task.yaml` on a local

## 星数曲线

```mermaid
xychart-beta
    title "youssefkaroud/alphaevolve-studio 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-28 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `a910fd93f933` · [字段定义](../../DATASET.md)*
