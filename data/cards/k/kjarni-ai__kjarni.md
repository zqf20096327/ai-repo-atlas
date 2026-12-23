# kjarni-ai/kjarni

⭐ 53 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/kjarni-ai/kjarni) · [官网](https://kjarni.ai) · 组织维护

**本地运行 transformer 模型的 Rust 推理引擎，多语言绑定**

Kjarni 是用 Rust 编写的推理引擎，单库约 28 MB，无需 Python 运行时、PyTorch、ONNX 导出或服务器，自研内核、GPU shader、tokenizer 与模型代码。支持转录、说话人分离、语音合成、嵌入、检索、分类、翻译、摘要与聊天，可从 Python、C#、Go、C++、Rust、浏览器或 CLI 调用，全部绑定走同一 C ABI。提供 OpenAI 兼容 API 的 serve 模式与面向 MCP 客户端的本地工具，模型首次使用时下载，支持离线。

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

- 约 28 MB 原生库，自研内核与 WebGPU shader，覆盖 Vulkan/DX12/Metal，无需安装 CUDA
- 六种语言绑定经同一 C ABI，输出与 PyTorch 对齐（嵌入误差 1e-6 级别，CI 校验）
- `kjarni serve` 暴露 OpenAI 兼容 API；`kjarni mcp` 为 Claude Code/Cursor 等提供本地工具
- 支持 safetensors 与 GGUF 内存映射加载，模型首次使用时下载并可离线运行

## 适用场景

- 在本地转录音频并做说话人分离，数据不出机器
- 给应用加嵌入检索、重排、分类或翻译，无需部署 Python 环境
- 从六种语言调用同一模型，得到一致的输出
- 为 MCP 客户端提供本地文件搜索、转录、摘要等工具

## 场景标签

`推理引擎` `语音识别` `语音合成` `语义搜索` · 领域:内容生成

## 证据(README 行号)

> L20: Kjarni is an inference engine written in Rust. It runs language, speech and vision models on your own machine (tran
> L22: It is one native library of about 28 MB. There's no Python runtime, no PyTorch, no ONNX export and no server to run
> L153: **As a server.** `kjarni serve` speaks OpenAI's API (chat, completions, embeddings, audio transcriptions and speec

## 星数曲线

```mermaid
xychart-beta
    title "kjarni-ai/kjarni 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 38 --> 54
    line [39, 41, 43, 44, 45, 46, 47, 50, 51, 52, 53]
```

2026-11-27 39 → 2026-12-23 53（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3f9644746601` · [字段定义](../../DATASET.md)*
