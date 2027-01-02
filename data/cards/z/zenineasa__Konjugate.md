# zenineasa/Konjugate

⭐ 51 · JavaScript · MPL-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/zenineasa/Konjugate) · [官网](https://konjugate.com) · 个人维护

**以图形式建模动力系统并仿真的跨平台桌面/浏览器应用**

Konjugate 让用户把动力系统画成组件图，每个关系用 LaTeX 写方程，由内置 C++ 引擎求解，覆盖 ODE、刚性方程与最多约化到指标 3 的微分代数方程，内置显式、自适应、Rosenbrock、BDF 与辛方法。运行中可调参、分叉运行、拟合实测数据、经 MQTT/OPC UA 对接实时传感器构成数字孪生，并可导出 C++/Python/FMU（FMI 2.0 与 3.0）或 SSP。以 macOS/Windows/Linux 应用与浏览器版分发，MPL 2.0 许可，处于公开 beta。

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

- 节点+关系的图式建模，方程以 LaTeX 书写，可复用子系统
- 运行中改参、分叉分支并回放；大模型分区并行求解
- 内置因果推断：从 CSV 时间序列提议变量间的驱动关系与方程
- Model Assistant 以自然语言生成可审查/撤销的模型修改；提供 MCP 服务器供外部 agent 调用引擎

## 适用场景

- 把热网络、电路、机械、控制器等集总参数系统建成可读的图模型
- 将模型与现场数据对接做数字孪生并在漂移时重新拟合
- 从论文方程重建已发表结果并对照验证
- 把模型导出为 FMU/C++/Python 用于联合仿真或部署

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Simulate dynamical systems as graphs: each relationship an equation you write in LaTeX, the whole system solved by
> L90: - **Describe it in words.** The Model Assistant turns a plain-language request into model changes you can review an
> L146: - **AI agents:** let your own agent (Claude Code, Claude Desktop or another MCP client) build models, run them and

## 星数曲线

```mermaid
xychart-beta
    title "zenineasa/Konjugate 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-22", "2026-12-24", "2027-01-02"]
    y-axis "stars" 46 --> 52
    line [47, 49, 50, 51, 51]
```

2026-12-04 47 → 2027-01-02 51（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a44e84cc051c` · [字段定义](../../DATASET.md)*
