# zenineasa/Konjugate

⭐ 51 · JavaScript · MPL-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/zenineasa/Konjugate) · [官网](https://konjugate.com) · 个人维护

**工程师/科研者用图+LaTeX 方程建模并仿真动力系统**

将动力系统建模为图：节点持有状态，关系上用 LaTeX 写方程，由内置 C++ 引擎求解（含显式、自适应、刚性 Rosenbrock、BDF 与辛方法）。运行中可调参、分叉场景，可拟合实测数据、经 MQTT/OPC UA 接入实时数据作数字孪生，可导出 C++/Python/FMU 或命令行无头运行。提供 macOS/Windows/Linux 安装包与浏览器版；MPL 2.0 许可，目前为公开 beta。浏览器版不含 C++ 插件、FMU 与 Model Assistant。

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

- 图式建模：每个关系一条 LaTeX 方程，组件可复用
- 内置多种积分器并附带 616 项精度检查
- 运行中调参/分叉、数据拟合与实时数字孪生
- MCP 接口供外部 AI agent 构建与运行模型

## 适用场景

- 把热网络、电路、机制等集总参数系统画成图并仿真
- 接入传感器数据让模型与真实系统保持同步
- 从 CSV 时间序列让因果推断提出变量关系草案
- 把模型导出为 FMU 用于其他仿真工具链

## 场景标签

`工作流自动化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Simulate dynamical systems as graphs: each relationship an equation you write in LaTeX, the whole system solved by
> L90: - **Describe it in words.** The Model Assistant turns a plain-language request into model changes you can review an
> L146: - **AI agents:** let your own agent (Claude Code, Claude Desktop or another MCP client) build models, run them and

## 星数曲线

```mermaid
xychart-beta
    title "zenineasa/Konjugate 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-22", "2026-12-24", "2026-12-29"]
    y-axis "stars" 39 --> 52
    line [40, 41, 47, 49, 50, 51, 51]
```

2026-11-30 40 → 2026-12-29 51（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `95dca4b628e7` · [字段定义](../../DATASET.md)*
