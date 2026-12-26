# lrusso/llama3pure

⭐ 26 · HTML · MIT · 推送 2026-12-24 · [GitHub](https://github.com/lrusso/llama3pure) · [官网](https://lrusso.github.io/llama3pure) · 个人维护

**纯 C/纯 JS 的 Llama 3 推理引擎，支持桌面/Node/浏览器运行**

为 Llama 3 与 Gemma 架构提供三个自包含推理引擎：纯 C（macOS/Linux/Windows 编译运行）、纯 JavaScript（Node.js）与纯 JavaScript（浏览器 Worker）。读取 Q8_0 量化的 GGUF 模型文件，支持流式 token 输出、多轮对话、system prompt 及 temperature/top_p/top_k 采样参数；浏览器端通过 WebGL 2/1 在 GPU 运行整个模型，无 WebGL 时回退纯 JavaScript。附带可本地打开的独立网页版本，并列出四个已测试模型在各引擎的可用性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个引擎：纯 C（桌面）、纯 JS（Node.js）、纯 JS（浏览器 Worker）
- 浏览器端整个模型以 WebGL 2/1 在 GPU 运行，无 WebGL 时回退 JavaScript
- 支持 GGUF（Q8_0）模型、流式 token 输出与多轮对话
- Worker 分片读取 GGUF 文件，可打开超过 2 GB 的文件

## 适用场景

- 在浏览器中直接运行 Llama 3/Gemma 模型生成文本
- 不依赖外部运行时依赖，在桌面用纯 C 引擎推理 GGUF 模型
- 在 Node.js 后端集成 Llama 3 多轮对话生成

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Three inference engines for Llama 3: pure C for desktop systems, pure JavaScript for Node.js, and pure JavaScript fo
> L185: - In Web environments, the whole model runs in the GPU with WebGL 2, or with WebGL 1 when WebGL 2 isn't available.

## 星数曲线

```mermaid
xychart-beta
    title "lrusso/llama3pure 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-27 26 → 2026-12-26 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f04484cd9151` · [字段定义](../../DATASET.md)*
