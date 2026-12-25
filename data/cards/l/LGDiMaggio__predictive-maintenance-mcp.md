# LGDiMaggio/predictive-maintenance-mcp

⭐ 135 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/LGDiMaggio/predictive-maintenance-mcp) · [官网](https://lgdimaggio.github.io/predictive-maintenance-mcp/) · 个人维护

**让 LLM 成为振动诊断助手的预测性维护 MCP 服务器**

面向可靠性/维护工程师的开源 MCP 服务器：将 LLM 接入 48 个本地专用端点（44 工具+4 提示），对振动信号执行故障频率检测、包络谱分析、ISO 20816-3 严重度分级与 HTML 诊断报告生成；支持读取设备手册提取轴承参数、在健康基线上训练异常检测器并对比资产历史变化。核心机制是'拒绝猜测'——诊断必须匹配谱证据，严重度措辞由服务器而非模型生成，支持自有的 CWRU 盲基准。需 Python 3.11、Git 与 uv，本地运行，数据不出本地基础设施。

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

- 48 个本地 MCP 端点（44 工具+4 提示），signal_id 全流程引用
- 无谱证据即拒绝诊断，严重度措辞由服务器撰写并引用 ISO 20816-3
- 基于 CWRU 数据集的盲基准，CI 守护可复现结果
- 附带 Claude Code 插件（9 个诊断技能）与 20 个示例信号

## 适用场景

- 对轴承振动 CSV 做故障频率核对与 ISO 严重度评估
- 在健康基线数据上训练异常检测器并标记异常信号
- 从设备手册 PDF 提取轴承型号并计算预期故障频率
- 生成带图表与故障标记的交互式 HTML 诊断报告

## 场景标签

`文档解析` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L14: An open-source MCP server that turns LLMs into condition monitoring assistants for reliability engineers. Its core 
> L64: The AI doesn't guess: it calls **48 specialized MCP endpoints** (44 tools + 4 prompts) running locally on your mach

## 星数曲线

```mermaid
xychart-beta
    title "LGDiMaggio/predictive-maintenance-mcp 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-25"]
    y-axis "stars" 117 --> 136
    line [118, 119, 120, 121, 122, 124, 125, 126, 127, 128, 129, 130, 131, 132, 134, 135]
```

2026-11-26 118 → 2026-12-25 135（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `1face692a9f9` · [字段定义](../../DATASET.md)*
