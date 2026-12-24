# maxgfr/csv-ai-analyzer

⭐ 87 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/maxgfr/csv-ai-analyzer) · [官网](https://csv-ai-analyzer.maxgfr.fr/) · 个人维护

**在浏览器中分析 CSV/Excel 表格并用自选 AI 模型提问的工具**

基于 Next.js 的 Web 应用：拖拽上传 CSV/Excel 文件，本地解析（自动检测分隔符、类型推断）、排序分页浏览、生成柱状/折线/饼/散点/面积图，并将数据交给用户自选的 AI 模型做摘要、异常检测与自然语言问答，流式输出 Markdown。隐私方面 API key 在浏览器内加密存储、数据不经应用服务器留存。可 Docker 自托管，也可直接用在线版；核心功能另发布为 npm 库 csv-charts-ai，可在 React/Node/CLI 中复用。使用自建端点时需该服务器 CORS 允许本应用。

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

- 支持 CSV 与 Excel(.xlsx) 上传，自动检测分隔符与列类型
- 多 AI 提供商接入：OpenAI、Anthropic、Google、Mistral 等，并支持 Ollama/LM Studio/vLLM 等 OpenAI 兼容本地端点
- API key 在浏览器内以 XChaCha20-Poly1305 加密存储，应用本身不存储用户数据
- 核心发布为独立 npm 库 csv-charts-ai，含 React 图表组件与可插拔 AI provider

## 适用场景

- 不把表格数据上传到第三方平台，在浏览器里探索 CSV 数据
- 接入本地 Ollama/LM Studio 端点对私有数据做 AI 问答
- 快速为数据集生成分组统计图表与质量检查
- 在自己的 React/Node 项目中集成 CSV AI 分析功能

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: A modern, elegant application to analyze your CSV and Excel (.xlsx) files with Artificial Intelligence using multip
> L31: ### 🤖 AI-Powered Analysis
> L33: - **Custom endpoint support**: Connect to Ollama, LM Studio, vLLM, or any OpenAI-compatible API

## 星数曲线

```mermaid
xychart-beta
    title "maxgfr/csv-ai-analyzer 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-18", "2026-12-24"]
    y-axis "stars" 85 --> 88
    line [86, 87, 87]
```

2026-11-25 86 → 2026-12-24 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bd6a985626c0` · [字段定义](../../DATASET.md)*
