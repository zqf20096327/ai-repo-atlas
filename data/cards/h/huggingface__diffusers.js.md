# huggingface/diffusers.js

⭐ 355 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/huggingface/diffusers.js) · [官网](https://huggingface.co/spaces/webgpu-kernels/diffusers.js) · 组织维护

**浏览器内本地运行扩散模型的 JS 库：图/视频/音乐/3D 生成**

将 Hugging Face Diffusers API 带到 JavaScript 环境的推理库，使用 WebGPU 与自定义内核在浏览器本地运行扩散模型，支持文生图、图像编辑、图生 3D、文生视频与文生音乐任务。通过 from_pretrained 从 Hub 加载 checkpoint，权重默认流式传输到 WebGPU 并缓存于 IndexedDB，支持设备支持检查、CPU offload 与显存释放。需要支持 WebGPU 的浏览器与 HTTPS/localhost 环境，Node.js 22.14+ 用于开发构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内经 WebGPU 本地运行扩散模型，无需服务器端推理
- 覆盖文生图、图像编辑、图生 3D、文生视频、文生音乐、超分辨率等多类 pipeline
- 权重流式加载并经 IndexedDB 验证缓存，支持 checkAvailability 设备检查
- 支持组件替换与模块化 pipeline（调度器、适配器、自编码器）

## 适用场景

- 在网页应用中让用户本地生成图像/视频/音乐
- 对不想上传数据到云端的应用做本地推理
- 为 checkpoint 加载自定义 pipeline 并与 Python 版对照验证

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L1: # Diffusers.js: local image, video, music and 3D generation in your browser
> L3: Run diffusion models locally with WebGPU. Diffusers.js brings the
> L42: |Text to video|WanPipeline|Wan 2.1|

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/diffusers.js 星数(近 14 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 39 --> 383
    line [67, 167, 258, 292, 304, 316, 320, 324, 333, 339, 346, 350, 355, 355]
```

2026-12-17 67 → 2027-01-01 355（+288）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0c415572dd29` · [字段定义](../../DATASET.md)*
