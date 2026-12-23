# LGDiMaggio/predictive-maintenance-mcp

⭐ 134 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/LGDiMaggio/predictive-maintenance-mcp) · [官网](https://lgdimaggio.github.io/predictive-maintenance-mcp/) · 个人维护

**把 LLM 接入为可靠性工程师的振动诊断助手（MCP server）**

面向可靠性/维护工程师的开源 MCP server：加载振动信号后，通过本地运行的 48 个 MCP 端点（44 工具+4 提示）让 AI 助手产出故障频率检测、包络谱轴承校验、ISO 20816-3 严重度评级与 HTML 诊断报告；核心设计规则是拒绝猜测——故障判定须有谱证据匹配，严重度措辞由 server 生成而非模型即兴。支持健康基线异常检测模型训练、设备手册读取与资产历史对比。另提供含 9 项技能的 Claude Code 插件。数据不出本地基础设施。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48 个本地 MCP 端点（44 tools + 4 prompts），信号以 signal_id 贯穿全流程
- 拒绝猜测机制：故障指示须匹配谱证据，严重度引用 ISO 20816-3
- 交互式 HTML 诊断报告与包络谱分析
- Claude Code 插件含 9 项技能、2 个 agent、3 条命令

## 适用场景

- 对我的振动 CSV 信号做轴承故障频率校验与严重度评估
- 用健康基线训练异常检测器并标记异常信号
- 读取设备手册提取轴承型号并计算特征故障频率
- 生成带图表和故障标记的完整诊断报告

## 场景标签

`AI 助手` `模型训练` · 领域:对话与助手

## 证据(README 行号)

> L14: An open-source MCP server that turns LLMs into condition monitoring assistants for reliability engineers. Its core 
> L64: The AI doesn't guess: it calls **48 specialized MCP endpoints** (44 tools + 4 prompts) running locally on your mach

## 星数曲线

```mermaid
xychart-beta
    title "LGDiMaggio/predictive-maintenance-mcp 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-23"]
    y-axis "stars" 116 --> 135
    line [117, 118, 119, 120, 121, 122, 124, 125, 126, 127, 128, 129, 130, 131, 132, 134, 134]
```

2026-11-24 117 → 2026-12-23 134（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `8a7bae2261da` · [字段定义](../../DATASET.md)*
