# maxgfr/csv-ai-analyzer

⭐ 87 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/maxgfr/csv-ai-analyzer) · [官网](https://csv-ai-analyzer.maxgfr.fr/) · 个人维护

**浏览器内 CSV/Excel 分析应用，可选本地或托管模型问答**

在浏览器中打开 CSV 与 Excel 文件，本地完成清洗、排序、筛选、列类型与缺失值检查、双文件比对及多种图表绘制并导出 SVG/PNG/CSV。AI 功能为可选：配置任意服务商的 API key 后提供摘要、异常列表、自然语言生成图表与对话问答，浏览器直连所选服务商；也可指向 OpenAI 兼容格式的本地服务器以保持在本地处理。文件不上传服务器，分析可通过链接或 .csvai 文件分享。无 API key 时基础分析功能仍可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件在本地读取，无账号、无上传服务器
- 支持 OpenAI/Anthropic/Google/Mistral 等，或任意 OpenAI 兼容本地端点（Ollama/LM Studio/vLLM）
- 分析结果可通过链接或 .csvai 文件分享，PDF/Markdown 导出
- 核心库以 npm 包 csv-charts-ai 发布，可在 Node.js 与浏览器使用

## 适用场景

- 在不上传数据的前提下检查 CSV 的缺失值、重复行与类型异常
- 对本地数据用本地模型做对话式提问，数据不出机器
- 绘制图表并导出为 SVG/PNG 或 PDF 报告
- 在自己的 Node.js 项目中复用 CSV 解析与图表库

## 场景标签

`数据分析` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L7: Open a CSV or Excel file in your browser, clean it up, chart it, and ask questions about it to the AI model you choo
> L25: **With an AI provider**
> L62: Open the settings, pick a provider (OpenAI, Anthropic, Google, Mistral and others) and a model, then paste your API

## 星数曲线

```mermaid
xychart-beta
    title "maxgfr/csv-ai-analyzer 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-01"]
    y-axis "stars" 85 --> 88
    line [86, 87, 87]
```

2026-12-03 86 → 2027-01-01 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `ff25d043d378` · [字段定义](../../DATASET.md)*
