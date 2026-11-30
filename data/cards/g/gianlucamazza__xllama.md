# gianlucamazza/xllama

⭐ 97 · C++ · MIT · 推送 2026-11-29 · [GitHub](https://github.com/gianlucamazza/xllama) · [官网](https://huggingface.co/collections/gianlucamazza/xllama-gguf-models-run-on-xbox-series-s-6aca0b32275cbe99dbf02d89) · 个人维护

**在 Xbox Series X|S 开发者模式上本地运行 LLM 的应用**

MIT 许可的独立项目（非微软官方），通过侧载 UWP 应用在 Xbox Series S/X 开发者模式上运行本地语言模型：聊天界面、局域网 OpenAI 兼容 API（默认关闭、无鉴权）、SD-Turbo 图像生成，以及实验性的设备端微调。C++17 核心按模型在 llama.cpp（GGUF）与 ONNX Runtime GenAI（DirectML）两个后端间调度，进程内仅驻留一个会话。安装走 Releases 侧载 MSIX 或从源码构建，模型从第三方单独下载。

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

- GGUF 走 llama.cpp、其余走 ONNX Runtime GenAI + DirectML 的双后端运行时调度
- 局域网 OpenAI 兼容 API 及原生 Ollama 聊天端点，默认关闭
- SD-Turbo 在主机上生成图像
- 实验性设备端 last-block 微调与合并 GGUF 服务

## 适用场景

- 把 Xbox Series S/X 开发者模式当本地 LLM 推理设备
- 在局域网内提供 OpenAI 兼容的推理端点
- 在主机上做图像生成与基准测试

## 场景标签

`推理引擎` `图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: xllama is a free, MIT-licensed open-source project for running local language models on Xbox Series X|S in Developer
> L113: Two backends, dispatched per model at runtime: GGUF through llama.cpp, everything else through ONNX Runtime GenAI 
> L56: - **Chat** — multi-turn pad UI with the default LFM2.5-350M model, plus other catalogue models you download.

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `02848a192fdb` · [字段定义](../../DATASET.md)*
