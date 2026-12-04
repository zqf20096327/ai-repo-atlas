# huggingface/huggingface.js

⭐ 2,628 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/huggingface/huggingface.js) · [官网](https://hf.co/docs/huggingface.js) · 组织维护

**JS 开发者接入 Hugging Face API 的官方库集合**

Hugging Face 官方维护的 JavaScript 库集合，内含 TypeScript 类型：@huggingface/hub 用于在 huggingface.co 上创建/删除仓库及提交/下载文件；@huggingface/inference 通过 Inference Providers 或专用 Inference Endpoints 调用 100,000+ 机器学习模型；另有 MCP 客户端与微型 Agent 库、GGUF/DDUF/LeRobot 数据集解析器、OpenUSD 网页查看器等包。库依赖现代特性，仅支持现代浏览器与 Node.js >= 18 / Bun / Deno，README 注明这些库仍处于早期阶段。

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

- 提供 @huggingface/hub、inference、mcp-client 等多个 JS 库
- @huggingface/inference 调用 100,000+ 机器学习模型
- 支持 npm、CDN/静态托管与 Deno（esm.sh）三种引入方式
- 内置 TS 类型，仅依赖现代浏览器 / Node.js >= 18 / Bun / Deno

## 适用场景

- 在 Node.js 或浏览器中调用 Hugging Face 推理接口
- 用 JS 管理 HF Hub 上的仓库与文件提交下载
- 构建可使用工具的 AI Agent（mcp-client / tiny-agents）

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: This is a collection of JS libraries to interact with the Hugging Face API, with TS types included.
> L15: - @huggingface/inference: Use all supported (serverless) Inference Providers or switch to Inference Endpoints (dedi

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/huggingface.js 星数(近 21 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2575 --> 2632
    line [2591, 2593, 2579, 2602, 2605, 2607, 2608, 2609, 2612, 2611, 2612, 2613, 2615, 2616, 2617, 2616, 2620, 2622, 2625, 2627, 2628]
```

2026-11-01 2,591 → 2026-12-04 2,628（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `62cb1a0a8a28` · [字段定义](../../DATASET.md)*
