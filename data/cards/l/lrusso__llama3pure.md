# lrusso/llama3pure

⭐ 26 · HTML · MIT · 推送 2026-11-16 · [GitHub](https://github.com/lrusso/llama3pure) · [官网](https://lrusso.github.io/llama3pure) · 个人维护

**三套 Llama3/Gemma 推理引擎：纯 C 桌面版、纯 JS 的 Node.js 与 Web 版**

为 Llama 3 与 Gemma 架构提供三个独立实现的推理引擎：纯 C 桌面命令行版、纯 JavaScript 的 Node.js 版与浏览器 Web 版（经 Worker 流式输出 token）。读取 GGUF 格式模型文件，支持单轮 prompt、JSON 聊天历史多轮对话、system prompt、temperature/top_p/top_k 采样参数与上下文超限提示。C 版用 make/cl 编译，Web 版另有无需 web 服务器的 base64 内嵌 Worker 独立版；README 注明 Web 引擎受浏览器 ArrayBuffer 限制仅能读取 2 GB 以内的 GGUF 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C 与纯 JavaScript 三套引擎实现，无外部运行时依赖
- 读取 GGUF 模型文件，支持 Llama 与 Gemma 架构
- Web 版经 Worker 逐 token 流式输出（progress/loaded/token/complete 事件）
- 提供无需 web 服务器的独立 HTML 版本

## 适用场景

- 在桌面终端用 C 引擎加载 GGUF 模型做本地文本生成
- 在 Node.js 后端集成 Llama3/Gemma 推理能力
- 在浏览器中不依赖服务器直接运行小模型对话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Three inference engines for Llama 3: pure C for desktop systems, pure JavaScript for Node.js, and pure JavaScript fo
> L34: |-model|Yes|Path to a GGUF model file.|-|

## 星数曲线

```mermaid
xychart-beta
    title "lrusso/llama3pure 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-22 26 → 2026-12-21 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f19efe7c230e` · [字段定义](../../DATASET.md)*
