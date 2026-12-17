# huggingface/huggingface.js

⭐ 2,644 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/huggingface/huggingface.js) · [官网](https://hf.co/docs/huggingface.js) · 组织维护

**JS/TS 开发者接入 Hugging Face API 的官方库集合**

一套与 Hugging Face API 交互的 JavaScript 库集合，含 TypeScript 类型。覆盖 Hub 仓库管理（创建/删除/上传/下载文件）、推理调用（Inference Providers 或专属 Inference Endpoints，可调用 100,000+ 模型）、MCP 客户端与小型 Agent 库、GGUF/DDUF/LeRobot 数据集解析器、Web 版 OpenUSD 查看器等 12 个包。运行于现代浏览器或 Node.js >= 18 / Bun / Deno，无 polyfill 依赖。通过 NPM 或 CDN 引入，需在账户设置中获取 HF access token。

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

- @huggingface/inference 调用 Inference Providers 或专属端点上的 100,000+ 模型
- @huggingface/hub 创建/删除仓库并提交、下载文件
- @huggingface/mcp-client 提供 MCP 客户端与基于 InferenceClient 的小型 Agent 库
- 支持现代浏览器、Node.js >= 18、Bun、Deno，无 polyfill 依赖

## 适用场景

- 在 JS/TS 应用中调用 Hugging Face 上的模型推理服务
- 用代码管理 Hugging Face Hub 上的模型与数据集仓库
- 在 Node/Bun/Deno 项目中构建使用工具的 AI Agent
- 解析远程托管的 GGUF 模型文件与 LeRobot 机器人数据集

## 场景标签

 · 领域:AI 生态/开发工具库

## 证据(README 行号)

> L12: This is a collection of JS libraries to interact with the Hugging Face API, with TS types included.
> L15: - @huggingface/inference: Use all supported (serverless) Inference Providers or switch to Inference Endpoints (dedi

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/huggingface.js 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2608 --> 2647
    line [2611, 2612, 2613, 2615, 2616, 2617, 2616, 2620, 2622, 2625, 2627, 2628, 2631, 2632, 2633, 2634, 2638, 2640, 2644, 2644]
```

2026-11-18 2,611 → 2026-12-17 2,644（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `98ed07f79194` · [字段定义](../../DATASET.md)*
