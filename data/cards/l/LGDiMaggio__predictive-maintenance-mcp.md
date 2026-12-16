# LGDiMaggio/predictive-maintenance-mcp

⭐ 132 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/LGDiMaggio/predictive-maintenance-mcp) · [官网](https://lgdimaggio.github.io/predictive-maintenance-mcp/) · 个人维护

**让 AI 助手为可靠性工程师提供基于证据的振动诊断**

开源 MCP 服务器，将 LLM 变成面向可靠性工程师的状态监测助手。核心设计规则是“拒绝猜测”：故障判定必须匹配频谱证据，不得仅凭文件名或统计参数推断；每条严重度结论引用 ISO 20816-3，报告中的评价性措辞由服务器生成而非模型即兴输出。提供 48 个本地 MCP 端点（44 工具+4 提示），支持包络谱分析、故障频率匹配、异常检测训练、HTML/Word 诊断报告，数据不离本地基础设施。另提供含 9 个技能的 Claude Code 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48 个专用 MCP 端点（44 工具 + 4 提示），本地运行，数据不出基础设施
- 基于 ISO 20816-3 的严重度分区评估，报告措辞由服务器固定生成
- 支持交互式 HTML 报告与 Word (.docx) 结构化导出
- 含 CWRU 数据集盲测基准，结果绑定可复现工件并由 CI 守护

## 适用场景

- 对轴承振动信号做故障频率匹配与严重度评估
- 在健康基线上训练异常检测器并标记异常信号
- 从设备手册提取型号规格并计算预期故障频率
- 生成含图表与故障标记的完整诊断报告

## 场景标签

 · 领域:工业/设备状态监测

## 证据(README 行号)

> L14: An open-source MCP server that turns LLMs into condition monitoring assistants for reliability engineers. Its core 
> L38: The AI doesn't guess: it calls **48 specialized MCP endpoints** (44 tools + 4 prompts) running locally on your mach

## 星数曲线

```mermaid
xychart-beta
    title "LGDiMaggio/predictive-maintenance-mcp 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 113 --> 132
    line [114, 117, 118, 119, 120, 121, 122, 124, 125, 126, 127, 128, 129, 130, 131, 131]
```

2026-11-17 114 → 2026-12-16 131（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `62855fd2a5f3` · [字段定义](../../DATASET.md)*
