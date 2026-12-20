# mybigday/llama.node

⭐ 24 · C++ · 推送 2026-12-11 · [GitHub](https://github.com/mybigday/llama.node) · 个人维护

**Node.js 开发者的 llama.cpp 绑定，本地运行 LLaMA 模型**

llama.cpp 的 Node.js binding，API 设计与 llama.rn 尽量保持一致，供 Node.js 环境加载 GGUF 模型执行推理。支持 macOS/Windows/Linux 与 Web（WASM/WebGPU），提供 Metal/Vulkan/CUDA GPU 加速变体；除文本补全外还支持类型化决策模型（/v1/systemone API）、多模态输入与实验性 TTS。通过 npm 发布，浏览器构建以可选包 @fugood/node-llama-wasm 提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨平台支持：macOS/Windows/Linux 原生构建及 WebAssembly/WebGPU 浏览器构建
- GPU 加速变体：Metal/Vulkan/CUDA，含各平台算力要求说明
- 类型化决策模型支持（choice/score，/v1/systemone API）
- 实验性 TTS：支持 OuteTTS、CSM 1B、CosyVoice 等模型家族

## 适用场景

- 在 Node.js 服务或工具中本地加载 GGUF 模型做推理
- 在浏览器中通过 WASM/WebGPU 运行 LLM
- 调用类型化决策模型对状态做选择/打分
- 在 Node 侧生成 TTS 语音

## 场景标签

`推理引擎` `多模态` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L7: An another Node binding of llama.cpp to make same API with llama.rn as much as possible.
> L32: npm install @fugood/llama.node

## 星数曲线

```mermaid
xychart-beta
    title "mybigday/llama.node 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-18", "2026-12-20"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-21 23 → 2026-12-20 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2904f84ea829` · [字段定义](../../DATASET.md)*
