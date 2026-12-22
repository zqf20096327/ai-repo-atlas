# stfurkan/bitgpu

⭐ 30 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/stfurkan/bitgpu) · 个人维护

**浏览器端 WebGPU 运行时：跑 1-bit/三值 LLM，访客 GPU 推理**

以 npm 包（ESM）分发的浏览器推理运行时，在访客 GPU 上运行 PrismML Bonsai 系列 1-bit 与三值模型，无服务器、零运行时依赖；权重直接从 Hugging Face Hub 以固定 commit 流式加载，缓存于 OPFS/Cache Storage。提供 Web Worker 入口避免阻塞页面、WebGPU 支持与显存预检、设备丢失恢复、整数解码、KV 快照保存恢复、JSON schema 约束输出、tool calling 与可选视觉文件入口。输出逐位对照 transformers/llama.cpp 参考实现校验。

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

- 1-bit 与三值模型的浏览器端 WebGPU 推理，零运行时依赖
- 权重从 Hugging Face Hub 固定 commit 流式加载并缓存，无需转换或自托管
- Web Worker 运行、GPU 支持预检与 DeviceLost 恢复机制
- KV 缓存快照跨轮复用与恢复、schema 约束 JSON 输出与 tool calling

## 适用场景

- 在网页里免服务器地跑 1-bit/三值 LLM 聊天
- 给 Web 应用加入本地推理的文本或图片理解能力
- 按浏览器与显存条件选择能装下的模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A WebGPU runtime for 1-bit and ternary language models. It runs in the browser, on the
> L28: npm install bitgpu
> L149: The engine takes token ids and returns token ids.

## 星数曲线

```mermaid
xychart-beta
    title "stfurkan/bitgpu 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-23 30 → 2026-12-22 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ec1f002aaf2b` · [字段定义](../../DATASET.md)*
