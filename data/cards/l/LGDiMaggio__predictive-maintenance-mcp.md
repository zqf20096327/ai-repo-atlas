# LGDiMaggio/predictive-maintenance-mcp

⭐ 137 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/LGDiMaggio/predictive-maintenance-mcp) · [官网](https://lgdimaggio.github.io/predictive-maintenance-mcp/) · 个人维护

**给可靠性工程师与 AI agent 提供振动诊断的 MCP 服务器**

开源 MCP 服务器，面向设备状态监测：计算振动烈度（ISO 20816-3 分区）、对比基线指出指标变化、标出频谱/包络谱中的显著频率、基于健康数据训练的异常检测模型标记异常记录、估算指标到达限值的时间，并检索 PDF 机器手册。所有计算在本机运行，由 Claude Desktop 等 AI 客户端或自有程序发起调用，返回结构化数据并生成 HTML/Word 报告。README 明确区分已测试、实验性与未验证功能，并声明未在真实运行机器上做过验证，烈度读数在 10–15 Hz 低频段偏低。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ISO 20816-3 烈度分区、基线变化评估、包络谱轴承故障频率核查等工程计算工具
- 基于用户自身健康 recordings 训练的异常检测模型
- 交互式 HTML 报告与 Word 报告生成
- 内置 CWRU/MathWorks 数据集样本信号的盲测 benchmark 与 Claude Code 插件

## 适用场景

- 用自然语言询问某台泵电机的振动烈度和是否需要检修
- 给自己的 agent 提供结构化的振动诊断工具调用
- 导入采集器导出的 CSV 信号做状态监测分析
- 按基准测试评估轴承故障核查能力

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L14: Predictive Maintenance MCP is an open-source MCP server for condition monitoring. It rates vibration severity, show
> L18: |Ask about a measurement in plain language. Get the numbers, the assumptions and the next check. No coding.|Give yo
> L124: ```bash

## 星数曲线

```mermaid
xychart-beta
    title "LGDiMaggio/predictive-maintenance-mcp 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 120 --> 138
    line [121, 122, 124, 125, 126, 127, 128, 129, 130, 131, 132, 134, 135, 137, 137]
```

2026-12-02 121 → 2027-01-01 137（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0a73d401ed58` · [字段定义](../../DATASET.md)*
