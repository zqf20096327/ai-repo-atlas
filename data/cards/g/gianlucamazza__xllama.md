# gianlucamazza/xllama

⭐ 100 · C++ · MIT · 推送 2026-12-03 · [GitHub](https://github.com/gianlucamazza/xllama) · [官网](https://huggingface.co/collections/gianlucamazza/xllama-gguf-models-run-on-xbox-series-s-6aca0b32275cbe99dbf02d89) · 个人维护

**在 Xbox Series X|S 开发者模式本地运行大语言模型**

MIT 许可的独立开源项目，通过侧载 UWP 应用在 Xbox Series X|S 开发者模式上运行本地语言模型推理：llama.cpp 处理 GGUF 模型（CPU 与自研 d3d12 GPU 后端），部分目录模型走 ONNX/DirectML。提供聊天界面、默认关闭且无鉴权的局域网 OpenAI/Ollama 兼容 API、SD-Turbo 图像生成与基准测试。模型需联网单独下载，不随包附带。使用需自备 Partner Center 开发者账户激活开发者模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp GGUF 推理，支持 CPU 与自研 d3d12 GPU 后端
- OpenAI 兼容与 Ollama 原生聊天端点的局域网 API（默认关闭、无鉴权）
- GGUF 模型支持 /v1/chat/completions 工具调用（含流式 tool_calls）
- SD-Turbo 控制台端图像生成与可追溯基准测试

## 适用场景

- 在 Xbox 主机开发者模式下离线运行聊天模型
- 把主机作为局域网内的本地推理 API 服务器
- 在游戏主机上测试小模型的推理速度与内存占用

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: xllama is a free, MIT-licensed open-source project for running local language models on Xbox Series X|S in Developer
> L132: Two runtimes, dispatched per model: GGUF through llama.cpp, on the CPU or on xllama's own `d3d12` GPU backend (GGU

## 星数曲线

```mermaid
xychart-beta
    title "gianlucamazza/xllama 星数(近 18 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 70 --> 102
    line [72, 83, 84, 85, 86, 87, 88, 89, 92, 93, 94, 96, 98, 97, 98, 99, 100, 100]
```

2026-11-06 72 → 2026-12-06 100（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f7b9eff355ef` · [字段定义](../../DATASET.md)*
