# kjarni-ai/kjarni

⭐ 53 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/kjarni-ai/kjarni) · [官网](https://kjarni.ai) · 组织维护

**本地运行 AI 模型的 Rust 推理引擎，多语言绑定**

用 Rust 编写的推理引擎，以约 28 MB 的原生库在本机运行语音、语言与视觉模型，覆盖语音转写与说话人分离、文本转语音、嵌入、检索、分类、翻译、摘要和聊天，提供 Python、C#、Go、C++、Rust、WASM 与 CLI 七种接口，全部经过同一 C ABI。引擎自带内核、GPU shader 与分词器，不包装 llama.cpp 或 ONNX Runtime，每个模型在 CI 中与 PyTorch 输出对齐校验。`kjarni serve` 暴露 OpenAI 兼容 API，`kjarni mcp` 为本地 agent 提供工具。GPU 路径为 WebGPU shader，速度在 GPU 上不及 CUDA 引擎。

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

- 单库约 28 MB，无 Python 运行时，首次用后可离线运行
- 同一 C ABI 支撑 Python/C#/Go/C++/Rust/WASM/CLI 七种接口
- `kjarni serve` 提供 OpenAI 兼容 API（chat/embeddings/audio 等）
- 模型输出与 PyTorch 参考实现在 CI 中对齐校验（嵌入误差 ≤1e-6 CPU）

## 适用场景

- 在无 Python 环境的程序里嵌入语音转写、嵌入或分类能力
- 用 OpenAI 客户端改 base_url 接入本地聊天模型
- 为 Claude Code/Cursor 等 MCP 客户端挂载本地文件搜索、转写工具
- 在浏览器 WebAssembly 里运行模型（quickstart.html 无需安装）

## 场景标签

`推理引擎` `语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L20: Kjarni is an inference engine written in Rust. It runs language, speech and vision models on your own machine (tran
> L22: It is one native library of about 28 MB. There's no Python runtime, no PyTorch, no ONNX export and no server to run
> L154: **As a server.** `kjarni serve` speaks OpenAI's API (chat, completions, embeddings, audio transcriptions and speec

## 星数曲线

```mermaid
xychart-beta
    title "kjarni-ai/kjarni 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2027-01-01"]
    y-axis "stars" 40 --> 54
    line [41, 43, 44, 45, 46, 47, 50, 51, 52, 53, 53]
```

2026-12-03 41 → 2027-01-01 53（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0a1218dc46c3` · [字段定义](../../DATASET.md)*
