# maxgfr/csv-ai-analyzer

⭐ 86 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/maxgfr/csv-ai-analyzer) · [官网](https://maxgfr.github.io/csv-ai-analyzer) · 个人维护

**自托管浏览器端工具：用多家 AI 分析 CSV/Excel 数据**

基于 Next.js 的浏览器端 CSV/Excel 分析应用：文件解析（自动/自定义分隔符、编码、表头）、数据表格预览、AI 生成数据摘要/异常检测/图表建议（柱/线/饼/散点/面积）。支持 OpenAI、Anthropic、Google、Mistral 等云厂商及 Ollama、LM Studio、vLLM 等 OpenAI 兼容自定义端点；API key 在浏览器内加密存储，数据不经服务端存储。可通过 Docker 自托管，核心另发布为 npm 库 csv-charts-ai。本地端点需允许应用 CORS。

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

- 支持 CSV 与 Excel (.xlsx) 解析，自动检测分隔符与列类型
- 多家 AI 提供商及 OpenAI 兼容自定义端点（Ollama/LM Studio/vLLM）
- AI 生成数据摘要、异常检测与图表建议，流式 Markdown 渲染
- 核心以 npm 库 csv-charts-ai 独立发布，Provider 可插拔

## 适用场景

- 拖入 CSV 让 AI 生成数据摘要与异常检测报告
- 自然语言提问数据集并得到图表建议
- 自托管部署后用本地 Ollama/vLLM 在本地分析敏感数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: A modern, elegant application to analyze your CSV and Excel (.xlsx) files with Artificial Intelligence using multip
> L34: - **Intelligent analysis** of your data with AI-generated insights
> L140: Click "Run Complete Analysis" and the AI will analyze your data, detect anomalies, and suggest relevant visualizat

## 星数曲线

```mermaid
xychart-beta
    title "maxgfr/csv-ai-analyzer 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-06"]
    y-axis "stars" 85 --> 88
    line [87, 86, 86]
```

2026-11-06 87 → 2026-12-06 86（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `dc5d9e1e60e0` · [字段定义](../../DATASET.md)*
