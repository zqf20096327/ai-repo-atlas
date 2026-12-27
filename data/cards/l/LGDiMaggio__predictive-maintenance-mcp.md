# LGDiMaggio/predictive-maintenance-mcp

⭐ 135 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/LGDiMaggio/predictive-maintenance-mcp) · [官网](https://lgdimaggio.github.io/predictive-maintenance-mcp/) · 个人维护

**给可靠性工程师的 MCP 服务器：让 LLM 做基于证据的振动诊断**

开源 MCP 服务器，将 LLM 接入为状态监测助手：AI 编排 48 个本地 MCP 端点（44 工具+4 提示词）完成载荷信号、包络谱轴承故障线检测、ISO 20816-3 引证的烈度分区与 HTML 诊断报告生成。核心设计为服务器拒绝猜测：故障判定须有频谱证据，评估措辞由服务器撰写而非模型即兴；最终判断留给工程师。支持在健康基线上训练异常检测器，含基于 CWRU 数据集的盲测基准与 Claude Code 插件（9 个诊断技能）。数据不出本地基础设施。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48 个本地 MCP 端点（44 工具+4 提示词），信号经 signal_id 从加载到报告全程引用
- 拒绝猜测机制：故障指示须匹配频谱证据，烈度声明引用 ISO 20816-3
- 支持读取设备手册 PDF 计算轴承特征频率并在包络谱中逐线检测
- 基于 CWRU 公开数据集的盲测可复现基准，由 CI 守护

## 适用场景

- 在 Claude Desktop 中对振动 CSV 信号做轴承故障检测与 ISO 烈度评估
- 在健康基线数据上训练异常检测器并标记新信号异常
- 从设备手册提取规格后自动计算并核查轴承故障频率
- 生成含图表与故障标记的交互式 HTML 诊断报告

## 场景标签

 · 领域:工业物联网/设备状态监测

## 证据(README 行号)

> L14: An open-source MCP server that turns LLMs into condition monitoring assistants for reliability engineers. Its core 
> L64: The AI doesn't guess: it calls **48 specialized MCP endpoints** (44 tools + 4 prompts) running locally on your mach
> L72: One route, from a fresh clone to a first diagnosis in Claude Desktop. You need Git, uv (it fetches Python 3.11 by i

## 星数曲线

```mermaid
xychart-beta
    title "LGDiMaggio/predictive-maintenance-mcp 星数(近 16 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-25", "2026-12-27"]
    y-axis "stars" 118 --> 136
    line [119, 120, 121, 122, 124, 125, 126, 127, 128, 129, 130, 131, 132, 134, 135, 135]
```

2026-11-28 119 → 2026-12-27 135（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `06d25d49332e` · [字段定义](../../DATASET.md)*
