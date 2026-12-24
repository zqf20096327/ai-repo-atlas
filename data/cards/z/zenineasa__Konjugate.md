# zenineasa/Konjugate

⭐ 51 · JavaScript · MPL-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/zenineasa/Konjugate) · [官网](https://konjugate.com) · 个人维护

**把动力系统画成图并用 C++ 引擎仿真的桌面/浏览器应用**

Konjugate 将集中式微分方程组拆成节点与关系组成的图，每条关系用 LaTeX 写方程，由原生 C++ 引擎求解；内置显式、自适应、刚性（Rosenbrock）、多步（BDF）与辛方法。运行中可改参数、fork 分支，可拟合测量数据、通过 MQTT/OPC UA 接入实时数据构成数字孪生，并导出 C++/Python/FMU。macOS 走 Homebrew/DMG，Windows 走商店/安装包，Linux 走 apt/AppImage，另有浏览器版（浏览器版省略 C++ providers、FMU、add-on 与 Model Assistant）。目前为公开 beta，引擎、文件格式与界面在版本间仍会变动。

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

- 图式建模：节点持状态、关系带 LaTeX 方程，组件可复用
- 运行中转向与 fork，多模型分块并行求解
- 数据驱动：拟合参数、从 CSV 做因果推断提议结构、MQTT/OPC UA 数字孪生
- 导出 C++/Python/FMI 2.0 与 3.0 FMU，项目格式公开文档化（MPL 2.0）

## 适用场景

- 把热网络、电路、机构等集总参数系统建模并仿真
- 接入传感器数据让模型跟随真实系统做数字孪生
- 从时序 CSV 出发让工具提议变量间的方程再人工审核
- 把模型导出为 FMU 或 C++ 代码在别处使用

## 场景标签

 · 领域:工程仿真/科学计算

## 证据(README 行号)

> L5: **Simulate dynamical systems as graphs: each relationship an equation you write in LaTeX, the whole system solved by
> L90: - **Describe it in words.** The Model Assistant turns a plain-language request into model changes you can review an
> L146: - **AI agents:** let your own agent (Claude Code, Claude Desktop or another MCP client) build models, run them and

## 星数曲线

```mermaid
xychart-beta
    title "zenineasa/Konjugate 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-22", "2026-12-24"]
    y-axis "stars" 38 --> 52
    line [39, 40, 41, 47, 49, 50, 51]
```

2026-11-25 39 → 2026-12-24 51（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `eb73d40c3091` · [字段定义](../../DATASET.md)*
