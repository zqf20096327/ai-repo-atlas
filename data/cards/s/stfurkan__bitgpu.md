# stfurkan/bitgpu

⭐ 30 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/stfurkan/bitgpu) · 个人维护

**浏览器端 WebGPU 运行时，跑 1-bit/三值 LLM**

运行在访客浏览器 GPU 上的 1-bit 与三值语言模型推理运行时，无服务器、零运行时依赖，ESM only。支持 PrismML Bonsai 系列 GGUF 权重（1-bit 与 ternary），权重直接从 Hugging Face Hub 流式加载并缓存于 OPFS；提供 Web Worker 运行方式使加载与解码不阻塞页面、GPU 设备丢失后的恢复机制、整数解码、KV cache 跨轮复用与快照、JSON schema 约束输出、工具调用、logprobs 及可选 vision 文件推理。通过 npm 安装或 CDN 引入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器端 WebGPU 推理，零运行时依赖，权重从 Hugging Face 流式加载缓存于 OPFS
- 整数解码（int8 默认）与 KV cache 跨轮复用、快照恢复
- JSON schema 输出、工具调用、logprobs、思考模式、图片输入
- checkWebGPU/checkModelFit 预检与 DeviceLostError 恢复机制

## 适用场景

- 在网页中直接运行 1-bit/三值量化模型进行对话，无需后端服务器
- 在 Web Worker 中跑推理保持页面流畅
- 给网页应用加图片理解或 schema 约束的结构化输出

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: A WebGPU runtime for 1-bit and ternary language models. It runs in the browser, on the
> L28: npm install bitgpu

## 星数曲线

```mermaid
xychart-beta
    title "stfurkan/bitgpu 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-20 30 → 2026-12-19 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `623c7ef678bb` · [字段定义](../../DATASET.md)*
