# zenineasa/Konjugate

⭐ 51 · JavaScript · MPL-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/zenineasa/Konjugate) · [官网](https://konjugate.com) · 组织维护

**用图加 LaTeX 方程建模动力系统的本地仿真工具**

以图结构组织集总参数常微分方程模型：节点承载状态，关系上直接书写 LaTeX 方程，由原生 C++ 引擎求解，内置显式、自适应、刚性（Rosenbrock）、多步（BDF）与辛积分方法。运行中可改参、分叉运行分支；支持拟合实测数据、经 MQTT/OPC UA 对接实时系统作为数字孪生、从 CSV 提出因果结构建议、导出 C++/Python/FMU/SSP。适用于 ODE 系统，不适用于 PDE 与需指标约简的非因果模型。桌面版覆盖 macOS/Windows/Linux，浏览器版省略 C++ providers、FMU 与 Model Assistant。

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

- 图式建模：节点存状态，关系上以 LaTeX 写方程，组件可复用
- 运行时可改参、分叉运行并对比分支；大模型分区并行求解
- 数字孪生：经 MQTT/OPC UA/数据日志连接实时系统并预报
- 导出独立 C++/Python 代码与 FMI 2.0/3.0 FMU，MPL 2.0 许可

## 适用场景

- 把热网络、电路、控制器等系统画成图并用方程仿真
- 把模型连接到实时测量数据做数字孪生
- 从 CSV 时间序列出发让工具建议变量间的因果结构
- 把模型导出为 FMU 或 C++/Python 代码用于其他流程

## 场景标签

 · 领域:工程仿真/系统建模

## 证据(README 行号)

> L5: **Simulate dynamical systems as graphs: each relationship an equation you write in LaTeX, the whole system solved by
> L90: - **Describe it in words.** The Model Assistant turns a plain-language request into model changes you can review an
> L146: - **AI agents:** let your own agent (Claude Code, Claude Desktop or another MCP client) build models, run them and

## 星数曲线

```mermaid
xychart-beta
    title "zenineasa/Konjugate 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 39 --> 52
    line [40, 41, 47, 49, 50, 51, 51]
```

2026-11-27 40 → 2026-12-26 51（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e85f4c8feee8` · [字段定义](../../DATASET.md)*
