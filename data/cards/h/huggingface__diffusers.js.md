# huggingface/diffusers.js

⭐ 167 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/huggingface/diffusers.js) · 组织维护

**在浏览器本地生成图像/视频/音乐的 JS 扩散模型库**

将 Hugging Face Diffusers API 带入 JavaScript 的库，借助 WebGPU 与 @huggingface/kernels 的自定义内核，在浏览器本地运行扩散模型，覆盖文本生成图像、图像编辑、超分辨率、文本生成视频（Wan 2.1）与文本生成音乐（ACE-Step 1.5）。通过 from_pretrained 从 Hub 加载 checkpoint，支持按 checkpoint 选择标准 pipeline 或直接导入特定 pipeline 类，可替换组件、复用 pipeline 并释放 GPU 内存。运行需 WebGPU 浏览器，首次运行需下载数 GB 权重。开发要求 Node.js 22.14+。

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

- 浏览器本地运行，基于 WebGPU 与自定义内核
- 覆盖图像生成/编辑、视频、音乐、超分多种任务管线
- 支持按 checkpoint 选择 pipeline、替换组件并检查设备可用性

## 适用场景

- 在网页应用中离线生成图像
- 在浏览器端生成短视频或音乐
- 检测用户设备是否支持某模型后加载运行

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Run diffusion models locally with WebGPU. Diffusers.js brings the
> L4: Hugging Face Diffusers API to JavaScript,
> L46: Use `DiffusionPipeline` to select a standard pipeline by

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/diffusers.js 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 57 --> 177
    line [67, 167]
```

2026-12-17 67 → 2026-12-18 167（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f363ed480f5d` · [字段定义](../../DATASET.md)*
