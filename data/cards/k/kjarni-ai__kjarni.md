# kjarni-ai/kjarni

⭐ 53 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/kjarni-ai/kjarni) · [官网](https://kjarni.ai) · 组织维护

**本地运行 AI 模型的 Rust 推理引擎：多语言绑定六类任务**

用 Rust 编写的推理引擎，以约 28 MB 单一原生库在本机运行语言、语音与视觉模型，覆盖语音识别、说话人分离、语音合成、嵌入、检索、分类、翻译、摘要与聊天，提供 Python、C#、Go、C++、Rust、WASM 与 CLI 接入。内核、GPU 着色器与分词器为自研，声明不封装 llama.cpp/ONNX Runtime，每个模型在 CI 中与 PyTorch 输出比对。`kjarni serve` 提供 OpenAI 兼容 API，`kjarni mcp` 为 agent 客户端提供本地工具。支持 Linux/Windows/macOS，MIT 或 Apache-2.0 双许可。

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

- 单一原生库约 28 MB，无需 Python 运行时与 PyTorch
- 统一 C ABI 的 Python/C#/Go/C++/Rust/WASM 绑定
- 自研 WebGPU 着色器（Vulkan/DX12/Metal），无需安装 CUDA
- OpenAI 兼容本地服务与 MCP 工具接口

## 适用场景

- 在离线环境本机转录音频并区分说话人
- 为应用添加嵌入检索、零样本分类或多语言翻译
- 本地起 OpenAI 兼容服务跑 LLM 聊天
- 给 Claude Code 等 MCP 客户端挂本地文件搜索与转录工具

## 场景标签

`推理引擎` `语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L20: Kjarni is an inference engine written in Rust. It runs language, speech and vision models on your own machine (tran
> L22: It is one native library of about 28 MB. There's no Python runtime, no PyTorch, no ONNX export and no server to run
> L153: **As a server.** `kjarni serve` speaks OpenAI's API (chat, completions, embeddings, audio transcriptions and speec

## 星数曲线

```mermaid
xychart-beta
    title "kjarni-ai/kjarni 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 38 --> 54
    line [39, 41, 43, 44, 45, 46, 47, 50, 51, 52, 53, 53]
```

2026-11-27 39 → 2026-12-25 53（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `415fa4adf0c9` · [字段定义](../../DATASET.md)*
