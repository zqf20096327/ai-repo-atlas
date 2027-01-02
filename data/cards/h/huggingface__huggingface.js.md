# huggingface/huggingface.js

⭐ 2,672 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/huggingface/huggingface.js) · [官网](https://hf.co/docs/huggingface.js) · 组织维护

**官方 JS 库集合：让 JavaScript 开发者调用 Hugging Face API**

Hugging Face 官方维护的一组 TypeScript/JavaScript 库，包含多个独立 npm 包：@huggingface/hub 用于在 Hub 上创建/删除仓库、提交与下载文件；@huggingface/inference 用于调用 Inference Providers 或专用 Inference Endpoints 访问 100,000+ 机器学习模型；另有 GGUF/DDUF 解析器、LeRobot 数据集读取器、OpenUSD 网页查看器、Jinja 模板引擎等。依赖现代运行时（现代浏览器/Node.js ≥18/Bun/Deno），不使用 polyfill。通过 NPM 或 CDN 安装。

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

- @huggingface/inference 调用 100,000+ 模型的 Inference Providers 与 Inference Endpoints
- @huggingface/hub 提供 Hub 仓库的创建、删除、文件提交与下载
- 支持 Node.js ≥18、Bun、Deno 与浏览器，含 TS 类型
- @huggingface/ollama-utils 维护与 Ollama 的模型兼容性

## 适用场景

- 在 JS/TS 应用中调用 Hugging Face 托管的推理模型
- 以编程方式管理 Hub 上的模型与数据集仓库
- 在浏览器中解析远程 GGUF 文件或渲染 OpenUSD 资产

## 场景标签

 · 领域:机器学习基础设施/SDK

## 证据(README 行号)

> L12: This is a collection of JS libraries to interact with the Hugging Face API, with TS types included.
> L15: - @huggingface/inference: Use all supported (serverless) Inference Providers or switch to Inference Endpoints (dedi

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/huggingface.js 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2623 --> 2676
    line [2627, 2628, 2631, 2632, 2633, 2634, 2638, 2640, 2644, 2645, 2646, 2648, 2650, 2655, 2656, 2657, 2659, 2663, 2670, 2672, 2672]
```

2026-12-03 2,627 → 2027-01-02 2,672（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5e8a21df49a9` · [字段定义](../../DATASET.md)*
