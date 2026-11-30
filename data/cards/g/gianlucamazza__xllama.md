# gianlucamazza/xllama

⭐ 97 · C++ · MIT · 推送 2026-11-29 · [GitHub](https://github.com/gianlucamazza/xllama) · [官网](https://huggingface.co/collections/gianlucamazza/xllama-gguf-models-run-on-xbox-series-s-6aca0b32275cbe99dbf02d89) · 个人维护

**在 Xbox Series X|S 开发者模式上本地运行 LLM 的应用**

MIT 许可的独立项目：在 Xbox Series X|S 开发者模式下通过侧载 UWP 应用实现控制台上的本地推理，共享 C++17 内核带两个前端（UWP 应用与 Linux CLI），按模型在 llama.cpp（GGUF）与 ONNX Runtime GenAI（DirectML）间分派后端。功能包括多轮对话、默认关闭且无鉴权的 OpenAI 兼容局域网 API、SD-Turbo 图像生成、基准测试与实验性的端侧微调。模型从 Hugging Face 目录单独下载，首启需联网；需自有 Partner Center 账号激活开发者模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 局域网 OpenAI 兼容 API 与原生 Ollama /api/chat、/api/generate 端点（默认关闭）
- GGUF/llama.cpp 与 ONNX Runtime GenAI/DirectML 双后端按模型运行时分派
- SD-Turbo 端侧图像生成与实验性 on-device last-block 微调
- Series S/X 的 tok/s 基准数据，附 Zenodo 存档研究报告

## 适用场景

- 把闲置的 Xbox Series X|S 作为本地 LLM 推理设备
- 在局域网内通过 OpenAI 兼容端点调用控制台上的模型
- 在游戏主机上做 SD-Turbo 图像生成实验

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: xllama is a free, MIT-licensed open-source project for running local language models on Xbox Series X|S in Developer
> L57: - **LAN API** — OpenAI-compatible and native Ollama chat (`/api/chat`, `/api/generate`, `/api/ps`) on your local ne
> L113: Two backends, dispatched per model at runtime: GGUF through llama.cpp, everything else through ONNX Runtime GenAI 

## 星数曲线

```mermaid
xychart-beta
    title "gianlucamazza/xllama 星数(近 19 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30"]
    y-axis "stars" 70 --> 100
    line [73, 74, 75, 76, 77, 72, 83, 84, 85, 86, 87, 88, 89, 92, 93, 94, 96, 98, 97]
```

2026-10-28 73 → 2026-11-30 97（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `147059c4b220` · [字段定义](../../DATASET.md)*
