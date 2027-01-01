# zenineasa/Konjugate

⭐ 51 · JavaScript · MPL-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/zenineasa/Konjugate) · [官网](https://konjugate.com) · 个人维护

**工程/科研用户：以图+LaTeX方程建模并仿真动力系统**

动力系统仿真应用：将系统画为节点与关系图，每条关系用 LaTeX 方程书写，由原生 C++ 引擎求解集总参数 ODE，内置显式、自适应、刚性（Rosenbrock）、多步（BDF）与辛方法。运行中可改参数、分叉运行，支持参数拟合、数字孪生（MQTT/OPC UA/数据日志）、由 CSV 提出因果结构、导出 C++/Python/FMU/SSP。桌面版覆盖 macOS/Windows/Linux，另有功能受限的浏览器版；桌面版处于公开 beta，文件格式与接口仍会变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 图+LaTeX 方程的集总参数 ODE 建模，C++ 引擎求解
- 运行中改参与任意时刻分叉运行并比较分支
- 数字孪生：对接 MQTT/OPC UA/数据日志实时同步
- 导出独立 C++/Python 与 FMI 2.0/3.0 FMU，支持 MCP 接入 AI agent

## 适用场景

- 搭建热网络、电路、机理、控制器的可读可改动力学模型
- 把模型与实测数据同步做数字孪生并预测
- 从论文方程复建已发表结果并对比
- 通过 MCP 让 AI agent 构建并运行模型

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: **Simulate dynamical systems as graphs: each relationship an equation you write in LaTeX, the whole system solved by
> L90: - **Describe it in words.** The Model Assistant turns a plain-language request into model changes you can review an
> L146: - **AI agents:** let your own agent (Claude Code, Claude Desktop or another MCP client) build models, run them and

## 星数曲线

```mermaid
xychart-beta
    title "zenineasa/Konjugate 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-22", "2026-12-24", "2027-01-01"]
    y-axis "stars" 40 --> 52
    line [41, 47, 49, 50, 51, 51]
```

2026-12-03 41 → 2027-01-01 51（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a1538fc6b0e3` · [字段定义](../../DATASET.md)*
