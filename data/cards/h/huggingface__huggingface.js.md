# huggingface/huggingface.js

⭐ 2,645 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/huggingface/huggingface.js) · [官网](https://hf.co/docs/huggingface.js) · 组织维护

**JavaScript 库集合：调用 Hugging Face Hub 与推理 API**

面向 JavaScript/TypeScript 开发者的 Hugging Face API 客户端库集合，含 TS 类型。包含 hub（仓库创建/删除、文件上传下载）、inference（调用 Inference Providers 或专用推理端点访问 10 万+ 模型）、gguf/dduf/lerobot 解析器、任务定义与 Jinja 模板等子包。支持现代浏览器、Node.js >= 18、Bun、Deno 运行，通过 NPM 或 CDN 安装，使用时需配置 HF access token。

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

- @huggingface/inference 支持 serverless Inference Providers 与专用推理端点
- @huggingface/hub 提供仓库创建/删除与文件提交/下载操作
- 支持浏览器、Node.js >= 18、Bun、Deno 多运行时
- 提供 GGUF、DDUF、LeRobot 数据集等格式的 JS 解析器

## 适用场景

- 在 JS/TS 项目中上传下载 Hugging Face Hub 模型与数据集文件
- 从浏览器或 Node 服务端调用 Hugging Face 托管模型推理
- 解析远程托管的 GGUF 模型文件或 LeRobot 机器人数据集

## 场景标签

 · 领域:AI 生态/SDK 与 API 客户端

## 证据(README 行号)

> L12: This is a collection of JS libraries to interact with the Hugging Face API, with TS types included.
> L15: - @huggingface/inference: Use all supported (serverless) Inference Providers or switch to Inference Endpoints (dedi

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/huggingface.js 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 2609 --> 2648
    line [2612, 2613, 2615, 2616, 2617, 2616, 2620, 2622, 2625, 2627, 2628, 2631, 2632, 2633, 2634, 2638, 2640, 2644, 2645]
```

2026-11-19 2,612 → 2026-12-18 2,645（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6d79b260beba` · [字段定义](../../DATASET.md)*
