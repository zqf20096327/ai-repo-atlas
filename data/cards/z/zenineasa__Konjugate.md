# zenineasa/Konjugate

⭐ 49 · JavaScript · MPL-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/zenineasa/Konjugate) · [官网](https://konjugate.com) · 个人维护

**图式动力系统仿真工具：LaTeX 写方程并运行数字孪生**

将动力系统建模为节点加关系的图，每条关系用 LaTeX 写微分方程，由原生 C++ 引擎求解，内置显式、自适应、Rosenbrock、BDF 与辛方法。运行中可改参数、分叉场景，支持拟合测量数据、连接 MQTT/OPC UA 等数据源作数字孪生、按 CSV 做因果推断、以自然语言经 Model Assistant 生成模型改动，并可导出 C++/Python/FMU 或以 MCP 接入 AI agent。macOS/Windows/Linux 有安装包，另有浏览器版（去掉部分功能）。README 声明处于公开测试期。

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

- 图中每条关系用 LaTeX 写方程，C++ 引擎按节点局部项组装求解
- 运行中改参数、分叉运行分支、重放结果，大模型分区并行
- 连接 MQTT/OPC UA/数据日志作数字孪生并随漂移重拟合
- 导出 FMI 2.0/3.0 FMU 与独立 C++/Python，提供 MCP 服务给 AI agent

## 适用场景

- 把热网络、电路、控制器等集总参数系统画成图直接仿真
- 把运行中模型同步到现场传感器数据做数字孪生
- 从论文方程重建已发表结果并与原文对比
- 用自然语言描述需求生成可审查的模型改动

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: Draw a system as components connected by relationships, write each one's equations, and run it. The same model can b
> L87: - **Describe it in words.** The Model Assistant turns a plain-language request into model changes you can review an
> L143: - **AI agents:** let your own agent (Claude Code, Claude Desktop or another MCP client) build models, run them and

## 星数曲线

```mermaid
xychart-beta
    title "zenineasa/Konjugate 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-18"]
    y-axis "stars" 34 --> 50
    line [35, 39, 40, 41, 47, 49, 49]
```

2026-11-19 35 → 2026-12-18 49（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `631fe8159d57` · [字段定义](../../DATASET.md)*
