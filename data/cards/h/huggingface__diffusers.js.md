# huggingface/diffusers.js

⭐ 350 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/huggingface/diffusers.js) · 组织维护

**在浏览器中本地运行扩散模型生成图像/视频/音乐**

将 Hugging Face Diffusers API 移植到 JavaScript 的库，通过 WebGPU 在浏览器端本地运行扩散模型，支持文生图、图像编辑、图像超分、文生视频与文生音乐任务，提供按 checkpoint 选取的标准 pipeline 与可替换组件的模块化 pipeline。权重默认流式加载至 WebGPU，缺失权重经 IndexedDB 缓存校验；提供 checkAvailability 设备支持检查、cpu device_map 与 cpu offload 控制显存占用。通过 npm 安装，运行需 WebGPU 浏览器与 HTTPS/localhost 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器端 WebGPU 本地推理，无需服务器后端
- 覆盖文生图、图像编辑、超分、文生视频、文生音乐五类 pipeline
- 权重流式加载与 IndexedDB 缓存校验，首跑可下载数 GB
- checkAvailability 轻量检查设备支持

## 适用场景

- 在网页应用中让用户本地生成图像或视频
- 为浏览器端提供文本生成音乐功能
- 在客户端对图像做放大超分处理

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L1: # Diffusers.js: local image, video and music generation in your browser
> L3: Run diffusion models locally with WebGPU. Diffusers.js brings the
> L37: |Text to image|Flux2KleinPipeline|Bonsai FLUX.2 Klein|

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/diffusers.js 星数(近 13 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 39 --> 378
    line [67, 167, 258, 292, 304, 316, 320, 324, 333, 339, 346, 350, 350]
```

2026-12-17 67 → 2026-12-29 350（+283）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `33f76343157b` · [字段定义](../../DATASET.md)*
