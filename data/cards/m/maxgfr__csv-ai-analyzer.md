# maxgfr/csv-ai-analyzer

⭐ 87 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/maxgfr/csv-ai-analyzer) · [官网](https://csv-ai-analyzer.maxgfr.fr/) · 个人维护

**浏览器内 CSV/Excel 分析工具，可选接入本地或托管 AI 模型问答**

基于 Next.js 的浏览器端数据分析应用：读取 .csv 与 .xlsx 文件，支持分隔符/编码/表头行修正、排序过滤、缺失值与异常行检查、双文件对比、柱/线/面积/饼/散点图导出 SVG/PNG/CSV，全程本地运行无上传服务器。AI 为可选功能：配 API key 后提供摘要、异常清单、自然语言绘图与多语言聊天报告，密钥加密存储；也可通过 OpenAI Chat Completions 兼容端点接 Ollama/LM Studio/vLLM 等本地模型。库版本发布于 npm 供项目复用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件在浏览器本地读取，无上传服务器，非 AI 功能无需 API key
- 聊天明确展示将发送的行数，可选择不发送任何数据
- 支持 Ollama/LM Studio/vLLM 等 OpenAI 格式本地端点
- 分析库 csv-charts-ai 发布于 npm，可在 Node.js 与浏览器使用

## 适用场景

- 在本地检查 CSV 的缺失值、重复行与类型错误
- 不写代码为数据生成图表并导出
- 用本地模型对表格数据做隐私敏感的问答分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: Open a CSV or Excel file in your browser, clean it up, chart it, and ask questions about it to the AI model you choo
> L15: **Without any API key**
> L44: To keep everything on your machine, use a local model.

## 星数曲线

```mermaid
xychart-beta
    title "maxgfr/csv-ai-analyzer 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-18", "2026-12-25"]
    y-axis "stars" 85 --> 88
    line [86, 87, 87]
```

2026-11-26 86 → 2026-12-25 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b4a6d47fca46` · [字段定义](../../DATASET.md)*
