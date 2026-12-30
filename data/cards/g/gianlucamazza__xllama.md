# gianlucamazza/xllama

⭐ 166 · C++ · MIT · 推送 2026-12-28 · [GitHub](https://github.com/gianlucamazza/xllama) · [官网](https://huggingface.co/collections/gianlucamazza/xllama-gguf-models-run-on-xbox-series-s-6aca0b32275cbe99dbf02d89) · 个人维护

**在 Xbox Series X|S 开发者模式上本地运行大语言模型**

MIT 许可的独立开源项目（非 Microsoft 或 Ollama 官方），把 llama.cpp 推理带到 Xbox Series X|S 主机上：提供侧载的 Developer Mode 应用（聊天界面、局域网 OpenAI/Ollama 兼容 API、SD-Turbo 图像生成）和 Linux CLI 两种前端。推理在主机本地执行，模型以 GGUF/ONNX 从 Hugging Face 目录单独下载，不随应用打包。LAN API 默认关闭且无认证，多数模型上下文上限 2048 token，一次仅处理一个请求。附带可复现的 tok/s 与内存基准流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GGUF 经 llama.cpp 在 CPU 或自研 d3d12 GPU 后端推理，部分模型走 ONNX/DirectML
- 局域网 OpenAI 兼容 API 与原生 Ollama 端点（/api/chat、/api/generate、/api/pull），默认关闭
- 支持流式 tool_calls，工具由客户端执行；含 embeddings 与图像生成
- 基准数据由提交的运行记录脚本生成，README 过期会触发 CI 失败

## 适用场景

- 在 Xbox 主机开发者模式下离线运行聊天模型
- 把主机作为局域网内的 OpenAI/Ollama 兼容推理端点
- 在主机上做小模型的速度与内存基准测试
- 复用 MIT 推理代码进行实验性端上微调

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L64: - **LAN API** — OpenAI-compatible and native Ollama chat (`/api/chat`, `/api/generate`, `/api/ps`) on your local ne
> L124: Shared C++17 core, WinRT-free and host-testable, with two front ends (Linux CLI and the UWP app).
> L125: Two runtimes, dispatched per model: GGUF through llama.cpp, on the CPU or on xllama's own `d3d12` GPU backend (GGU

## 星数曲线

```mermaid
xychart-beta
    title "gianlucamazza/xllama 星数(近 16 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 91 --> 172
    line [97, 98, 99, 100, 101, 102, 104, 107, 110, 112, 113, 114, 132, 146, 157, 166]
```

2026-12-01 97 → 2026-12-30 166（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7f84cb754ec9` · [字段定义](../../DATASET.md)*
