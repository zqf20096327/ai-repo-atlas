# huggingface/huggingface.js

⭐ 2,632 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/huggingface/huggingface.js) · [官网](https://hf.co/docs/huggingface.js) · 组织维护

**面向 JS 开发者接入 Hugging Face API 的库集合**

一组与 Hugging Face API 交互的 JavaScript/TypeScript 库集合，含 TS 类型：@huggingface/hub 管理仓库与文件上传下载，@huggingface/inference 调用 Inference Providers 或专用 Inference Endpoints 访问 100,000+ 模型，另含 MCP 客户端、GGUF/DDUF 解析器、LeRobot 数据集解析、OpenUSD Web 查看器、Jinja 模板引擎与 tiny-agents 工具调用 Agent 库。通过 NPM 或 CDN 安装，运行于现代浏览器、Node.js >= 18、Bun 或 Deno。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- @huggingface/inference 调用 serverless Inference Providers 或 Inference Endpoints 访问 100,000+ 模型
- @huggingface/hub 创建/删除仓库、提交与下载文件
- @huggingface/mcp-client 提供 MCP 客户端与小型 Agent 库
- 无需 polyfill，支持现代浏览器/Node.js>=18/Bun/Deno

## 适用场景

- 在 JS/TS 项目中调用 Hugging Face 托管的模型推理服务
- 通过代码管理 Hugging Face Hub 上的模型仓库与文件
- 在浏览器或 Deno/Bun 环境中接入 Hugging Face API

## 场景标签

 · 领域:机器学习基础设施/SDK

## 证据(README 行号)

> L12: This is a collection of JS libraries to interact with the Hugging Face API, with TS types included.
> L15: - @huggingface/inference: Use all supported (serverless) Inference Providers or switch to Inference Endpoints (dedi

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/huggingface.js 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2599 --> 2635
    line [2602, 2605, 2607, 2608, 2609, 2612, 2611, 2612, 2613, 2615, 2616, 2617, 2616, 2620, 2622, 2625, 2627, 2628, 2631, 2632, 2632]
```

2026-11-08 2,602 → 2026-12-08 2,632（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d64015b8b60c` · [字段定义](../../DATASET.md)*
