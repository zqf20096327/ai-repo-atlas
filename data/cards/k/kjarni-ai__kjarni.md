# kjarni-ai/kjarni

⭐ 53 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/kjarni-ai/kjarni) · [官网](https://kjarni.ai) · 组织维护

**给开发者的本地 Rust 推理引擎：多语言绑定跑语音/NLP/LLM 模型**

用 Rust 编写的原生推理引擎，在本地机器上运行语音与语言模型，能力覆盖转录、说话人分离、语音合成、嵌入、搜索、分类、翻译、摘要与聊天，通过 Python、C#、Go、C++、Rust、CLI、浏览器及 OpenAI 兼容服务器（kjarni serve）与 MCP 工具（kjarni mcp）暴露。单一约 28 MB 原生库，不依赖 Python 运行时；每个模型在 CI 中与 PyTorch 参考实现比对输出。GPU 走自研 WebGPU 着色器，无需安装 CUDA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套引擎覆盖语音识别/说话人分离/TTS/嵌入/分类/翻译/聊天等能力，统一 C ABI 保证各语言输出一致
- 所有模型与 PyTorch 参考实现做 CI 级输出一致性校验
- 自研 Rust 运行时与 WGSL 着色器，支持 NVIDIA/AMD/Intel/Apple GPU 且无需安装 CUDA
- 提供 OpenAI 兼容服务器与面向 Claude Code/Cursor 等 MCP 客户端的本地工具

## 适用场景

- 在本地离线转录音频并区分说话人
- 在多语言项目中用同一引擎做嵌入/检索/分类
- 通过 OpenAI 兼容 API 在本机跑聊天模型并约束 JSON 输出
- 在浏览器端用 WebAssembly 运行模型

## 场景标签

`推理引擎` `语音识别` `语音合成` `语义搜索` · 领域:内容生成

## 证据(README 行号)

> L20: Kjarni is an inference engine written in Rust. It runs language, speech and vision models on your own machine (tran
> L22: It is one native library of about 28 MB. There's no Python runtime, no PyTorch, no ONNX export and no server to run
> L154: **As a server.** `kjarni serve` speaks OpenAI's API (chat, completions, embeddings, audio transcriptions and speec

## 星数曲线

```mermaid
xychart-beta
    title "kjarni-ai/kjarni 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2027-01-02"]
    y-axis "stars" 42 --> 54
    line [43, 44, 45, 46, 47, 50, 51, 52, 53, 53]
```

2026-12-04 43 → 2027-01-02 53（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `16e9169495d7` · [字段定义](../../DATASET.md)*
