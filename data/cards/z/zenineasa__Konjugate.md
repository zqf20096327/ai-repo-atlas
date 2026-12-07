# zenineasa/Konjugate

⭐ 49 · JavaScript · MPL-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/zenineasa/Konjugate) · [官网](https://konjugate.com) · 个人维护

**以 LaTeX 方程建图的常微分系统模拟器，可数字孪生与导出 FMU**

把动力系统画成组件图、在关系上写 LaTeX 方程，由原生 C++ 引擎求解的建模仿真应用。内置显式、自适应、刚性（Rosenbrock）、多步（BDF）与辛方法，支持运行中调参与分叉运行、按测量数据拟合参数、经 MQTT/OPC UA 连接实时系统作数字孪生、导出 C++/Python/FMU。提供 macOS（Homebrew/DMG）、Windows（商店/安装包）、Linux（apt/AppImage）与浏览器版，浏览器版不含 C++ providers、FMU 与 Model Assistant；处于公开 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 图形化建模：节点持状态、关系携带 LaTeX 方程，支持子系统复用
- C++ 引擎内置显式、Rosenbrock、BDF 与辛等多种积分方法
- 运行中改参数、任意时刻分叉运行并回放；大模型分区并行
- MCP 接口可供 AI agent 构建与运行模型，Model Assistant 以自然语言改模型

## 适用场景

- 对热网络、电路、控制器、种群等集总参数系统做 ODE 仿真
- 把运行中的模型接入传感器数据做数字孪生并预测
- 从 CSV 时序数据出发由因果推断提出模型结构再人工确认
- 导出 FMU 或 C++/Python 代码集成到其他流程

## 场景标签

 · 领域:工程仿真/科学计算

## 证据(README 行号)

> L5: **Simulate dynamical systems as graphs: each relationship an equation you write in LaTeX, the whole system solved by
> L87: - **Describe it in words.** The Model Assistant turns a plain-language request into model changes you can review an
> L145: - **AI agents:** let your own agent (Claude Code, Claude Desktop or another MCP client) build models, run them and

## 星数曲线

```mermaid
xychart-beta
    title "zenineasa/Konjugate 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 31 --> 50
    line [32, 33, 34, 35, 39, 40, 41, 47, 49, 49]
```

2026-11-07 32 → 2026-12-07 49（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f9b11d58fc9a` · [字段定义](../../DATASET.md)*
