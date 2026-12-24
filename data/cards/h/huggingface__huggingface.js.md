# huggingface/huggingface.js

⭐ 2,656 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/huggingface/huggingface.js) · [官网](https://hf.co/docs/huggingface.js) · 组织维护

**面向 JS/TS 开发者的 Hugging Face API 客户端库集合**

Hugging Face 官方维护的 JS 库集合，含 TypeScript 类型定义：@huggingface/hub 管理 Hub 仓库（创建/删除、提交与下载文件），@huggingface/inference 通过 Inference Providers 或专用 Inference Endpoints 调用 100,000+ 机器学习模型，另有 GGUF/DDUF/LeRobot 数据集解析器、OpenUSD 网页查看器、Jinja 模板引擎等子包。仅支持现代浏览器与 Node.js >= 18 / Bun / Deno，通过 NPM、CDN 或 esm.sh 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- @huggingface/inference 接入 Inference Providers 与专用 Inference Endpoints，调用 100,000+ 模型
- @huggingface/hub 支持仓库创建/删除、文件提交与下载
- 远程 GGUF 解析器与 LeRobot 数据集解析（基于 ranged HTTP 请求）
- 内置 TS 类型，无需 polyfill 与额外依赖，支持 Node/Bun/Deno/现代浏览器

## 适用场景

- 在 JS/TS 项目中直接调用 Hugging Face 托管的推理模型
- 以代码方式管理 Hugging Face Hub 上的仓库与文件
- 在网页中解析 GGUF 模型文件或渲染 OpenUSD 资产

## 场景标签

 · 领域:AI 开发工具/SDK

## 证据(README 行号)

> L12: This is a collection of JS libraries to interact with the Hugging Face API, with TS types included.
> L14: - @huggingface/hub: Interact with huggingface.co to create or delete repos and commit / download files
> L15: - @huggingface/inference: Use all supported (serverless) Inference Providers or switch to Inference Endpoints (dedi

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/huggingface.js 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2611 --> 2659
    line [2615, 2616, 2617, 2616, 2620, 2622, 2625, 2627, 2628, 2631, 2632, 2633, 2634, 2638, 2640, 2644, 2645, 2646, 2648, 2650, 2655, 2655]
```

2026-11-25 2,615 → 2026-12-24 2,655（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ae61d3068b31` · [字段定义](../../DATASET.md)*
