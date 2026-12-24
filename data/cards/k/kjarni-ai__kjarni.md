# kjarni-ai/kjarni

⭐ 53 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/kjarni-ai/kjarni) · [官网](https://kjarni.ai) · 组织维护

**本地运行 AI 模型的 Rust 推理引擎，多语言多能力**

用 Rust 编写的本地推理引擎，单个约 28 MB 原生库，无需 Python 运行时、PyTorch、ONNX 导出或服务器。支持语音转文字、说话人分离、语音合成、嵌入、检索、重排序、分类、翻译、摘要与聊天生成，从 Python、C#、Go、C++、Rust、CLI 或浏览器调用，所有绑定经同一 C ABI 输出一致。自带 CPU SIMD 内核与 WebGPU WGSL 着色器（Vulkan/DX12/Metal），不含 CUDA。`kjarni serve` 提供 OpenAI 兼容 API，`kjarni mcp` 向 MCP 客户端提供本地工具。模型首次使用时下载并缓存，之后可离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单库约 28 MB，无 Python/PyTorch/ONNX/服务器依赖，输出与 PyTorch 对齐校验
- 覆盖语音、文本、视觉能力：STT、TTS、嵌入、重排序、分类、翻译、摘要、聊天、CLIP 图搜
- 支持 Python/C#/Go/C++/Rust/浏览器/CLI 多语言绑定与 OpenAI 兼容本地服务器
- 自带 WGSL GPU 着色器（NVIDIA/AMD/Intel/Apple），无需安装 CUDA

## 适用场景

- 在本地机器上离线运行语音转文字与说话人分离
- 为应用内嵌零样本分类、嵌入检索与重排序
- 本地起 OpenAI 兼容 API 供现有客户端调用
- 给 Claude Code/Cursor 等 MCP 客户端添加本地文件搜索、转写工具

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: Kjarni is an inference engine written in Rust. It runs language, speech and vision models on your own machine (tran
> L153: **As a server.** `kjarni serve` speaks OpenAI's API (chat, completions, embeddings, audio transcriptions and speec
> L155: **For AI agents.** `kjarni mcp` gives Claude Code, Cursor and other MCP clients local tools: search a folder (docu

## 星数曲线

```mermaid
xychart-beta
    title "kjarni-ai/kjarni 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 38 --> 54
    line [39, 41, 43, 44, 45, 46, 47, 50, 51, 52, 53, 53]
```

2026-11-27 39 → 2026-12-24 53（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `599517d0ee88` · [字段定义](../../DATASET.md)*
