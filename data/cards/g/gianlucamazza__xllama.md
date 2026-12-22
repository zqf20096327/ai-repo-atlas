# gianlucamazza/xllama

⭐ 113 · C++ · MIT · 推送 2026-12-20 · [GitHub](https://github.com/gianlucamazza/xllama) · [官网](https://huggingface.co/collections/gianlucamazza/xllama-gguf-models-run-on-xbox-series-s-6aca0b32275cbe99dbf02d89) · 组织维护

**在 Xbox Series X|S 上本地运行大语言模型的应用**

MIT 许可的独立开源项目，在 Xbox Series X|S（开发者模式）上以 UWP 应用形式运行本地语言模型推理：内置聊天界面、可选的局域网 API（兼容 OpenAI 与 Ollama 协议，默认关闭且无鉴权）、SD-Turbo 图像生成与基准测试。推理基于 llama.cpp（GGUF，CPU 与 D3D12 GPU 后端）及 ONNX 导出模型，模型不含在包内，需联网从目录下载，推荐 LFM2.5-350M。另提供无需主机的 Linux CLI 构建。局域网 API 一次仅处理一个请求，多数模型上下文上限 2048 token。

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

- 在 Xbox Series S 实测模型目录，附带可追溯的 tok/s 与内存基准数据
- OpenAI 兼容 API 与 Ollama 原生端点（/api/chat 等），支持流式 tool_calls 与 embeddings
- CPU（llama.cpp）与 D3D12 GPU 双推理后端，另有 ONNX/DirectML 导出模型
- 提供 Linux CLI 前端，无需游戏主机即可运行

## 适用场景

- 把 Xbox 主机当作本地 LLM 推理设备跑聊天
- 在局域网内用 OpenAI/Ollama 客户端调用主机上的模型
- 在小内存设备上测试小型 GGUF 模型的实际速度与占用

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: xllama is a free, MIT-licensed open-source project for running local language models on Xbox Series X|S. It comes in
> L64: - **LAN API** — OpenAI-compatible and native Ollama chat (`/api/chat`, `/api/generate`, `/api/ps`) on your local ne

## 星数曲线

```mermaid
xychart-beta
    title "gianlucamazza/xllama 星数(近 16 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22"]
    y-axis "stars" 91 --> 115
    line [93, 94, 96, 98, 97, 98, 99, 100, 101, 102, 104, 107, 110, 112, 113, 113]
```

2026-11-23 93 → 2026-12-22 113（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `304ad0c4edcf` · [字段定义](../../DATASET.md)*
