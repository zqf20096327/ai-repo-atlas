# gianlucamazza/xllama

⭐ 98 · C++ · MIT · 推送 2026-11-28 · [GitHub](https://github.com/gianlucamazza/xllama) · [官网](https://huggingface.co/collections/gianlucamazza/xllama-gguf-models-run-on-xbox-series-s-6aca0b32275cbe99dbf02d89) · 个人维护

**在 Xbox Series X|S 开发者模式上本地运行 LLM 的应用**

MIT 许可的独立项目（非微软官方），通过侧载 UWP 应用在 Xbox Series X|S 开发者模式上运行本地语言模型：多轮聊天、局域网内 OpenAI 兼容 API（默认关闭、无认证）、SD-Turbo 图像生成与实验性的端上 fine-tuning。共享 C++17 核心，运行时按模型分派到 llama.cpp（GGUF）或 ONNX Runtime GenAI + DirectML 两种后端；模型不含在包内，首次启动联网下载默认模型 LFM2.5-350M。附基准测试与 Zenodo 研究报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GGUF 走 llama.cpp、其余走 ONNX Runtime GenAI + DirectML 的双后端运行时分派
- 局域网 OpenAI 兼容 API 与原生 Ollama 端点（/api/chat 等），默认关闭且无认证
- SD-Turbo 端上图像生成，实验性端上 last-block fine-tune
- 进程内常驻单会话，受 UWP/AppContainer 限制（无 mmap/dlopen）

## 适用场景

- 把闲置的 Xbox Series X|S 当作本地 LLM 推理设备
- 在局域网内用 OpenAI 兼容客户端调用主机上的模型
- 在游戏主机上测试小型模型的推理速度与基准

## 场景标签

`推理引擎` `模型评测` `图像生成` `微调` · 领域:评测与运维

## 证据(README 行号)

> L3: xllama is a free, MIT-licensed open-source project for running local language models on Xbox Series X|S in Developer
> L113: Two backends, dispatched per model at runtime: GGUF through llama.cpp, everything else through ONNX Runtime GenAI 

## 星数曲线

```mermaid
xychart-beta
    title "gianlucamazza/xllama 星数(近 19 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 70 --> 100
    line [73, 74, 75, 76, 77, 72, 83, 84, 85, 86, 87, 88, 89, 92, 93, 94, 96, 98, 98]
```

2026-10-27 73 → 2026-11-29 98（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `2ef9898bb233` · [字段定义](../../DATASET.md)*
