# stfurkan/bitgpu

⭐ 31 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/stfurkan/bitgpu) · 个人维护

**浏览器内 WebGPU 运行时：运行 1-bit/三值量化 LLM**

在访客浏览器 GPU 上运行 1-bit 与三值量化语言模型的 WebGPU 运行时，无服务器、零运行时依赖。通过 preset 机制指向 Hugging Face Hub 上固定 commit 的权重文件，缓存至 OPFS 或 Cache Storage，模型只下载一次。提供整数运算解码、KV 缓存跨轮复用、GPU 设备丢失恢复、Web Worker 加载、tool calling、JSON schema 约束输出与可选视觉文件入口。ESM only，需浏览器支持 WebGPU compute。README 附与 transformers.js 及多 GPU 上的速度对照数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内运行 GGUF 格式的 1-bit/三值 Bonsai 模型，无服务器、零运行时依赖
- 整数运算解码（int8 默认）与 q8 KV 缓存选项
- checkWebGPU/checkModelFit 预检 + DeviceLostError 恢复机制
- 支持 tool calling、JSON schema 约束输出、KV 缓存快照保存/恢复与视觉文件（opt-in）

## 适用场景

- 在网页里让访客本地直接对话量化 LLM
- 构建无需后端 GPU 服务器的浏览器端 AI 应用
- 在 Web Worker 中加载模型避免阻塞页面

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A WebGPU runtime for 1-bit and ternary language models. It runs in the browser, on the
> L11: bitgpu runs PrismML's Bonsai models from their published GGUF files.

## 星数曲线

```mermaid
xychart-beta
    title "stfurkan/bitgpu 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-26 30 → 2026-12-25 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ed9d45b7b164` · [字段定义](../../DATASET.md)*
