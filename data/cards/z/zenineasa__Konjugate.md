# zenineasa/Konjugate

⭐ 49 · JavaScript · MPL-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/zenineasa/Konjugate) · [官网](https://konjugate.com) · 组织维护

**工程仿真工具：把动力学系统画成图并用 C++ 引擎求解**

以图结构建模集总参数动力学系统：节点持有状态，关系用 LaTeX 写方程，由内置 C++ 引擎用显式/隐式/Rosenbrock/BDF/辛等方法求解。支持运行中调参、分叉运行、参数拟合、经 MQTT/OPC UA 接入实时数据作数字孪生、导出 C++/Python/FMU。桌面版覆盖 macOS/Windows/Linux，另有浏览器版（裁剪 C++ provider、FMU 与 Model Assistant）。目前为公开 beta。MPL 2.0 许可。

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

- LaTeX 方程图建模，原生 C++ 引擎含 Rosenbrock/BDF/辛方法
- 运行中转向、分叉运行、数字孪生同步与 FMU 导入导出
- CSV 导入后因果推断提出变量关系供人工审核
- MCP 接口供 Claude Code/Claude Desktop 等 agent 调用引擎建模

## 适用场景

- 把热网络、电路、控制器等系统画成图并仿真
- 接 MQTT/OPC UA 数据源给真实设备建数字孪生
- 从测量数据拟合模型参数或由因果推断提议结构
- 让 AI agent 通过 MCP 建模并调用仿真引擎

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
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-19"]
    y-axis "stars" 34 --> 50
    line [35, 39, 40, 41, 47, 49, 49]
```

2026-11-20 35 → 2026-12-19 49（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8138f75d50ba` · [字段定义](../../DATASET.md)*
