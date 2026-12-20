# kjarni-ai/kjarni

⭐ 51 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/kjarni-ai/kjarni) · [官网](https://kjarni.ai) · 组织维护

**本地运行 AI 模型的 Rust 推理引擎，多语言绑定**

Kjarni 是用 Rust 编写的推理引擎，可在本地运行语言、语音和视觉模型：转录、说话人分离、语音合成、嵌入、检索、分类、翻译、摘要与对话，提供 Python、C#、Go、C++、Rust、CLI 和浏览器（WASM）接口。本体为一个约 28 MB 的原生库，不依赖 Python 运行时、PyTorch 或 ONNX Runtime；输出与 PyTorch 参考实现逐项比对验证。通过 OpenAI 兼容 API 提供服务端模式，并提供 MCP 工具供 Claude Code、Cursor 等 agent 客户端使用。支持 Linux/Windows/macOS，采用 MIT 或 Apache-2.0 双许可。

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

- 单一原生库（约 28 MB），无需 Python 运行时或 PyTorch
- 语音转录（含说话人分离）、TTS、嵌入、重排、分类、翻译、摘要、聊天等能力矩阵
- OpenAI 兼容 API 服务端（chat/embeddings/audio 等端点）
- MCP 工具模式，供 Claude Code、Cursor 等客户端调用本地工具

## 适用场景

- 在本地离线转录音频并区分说话人
- 在多语言应用中嵌入推理能力而无需 Python 环境
- 用 OpenAI 客户端接入本地 LLM 聊天服务
- 为本地 AI agent 提供文件检索、转录、分类等 MCP 工具

## 场景标签

`推理引擎` `语音识别` `语音合成` `语义搜索` · 领域:内容生成

## 证据(README 行号)

> L20: Kjarni is an inference engine written in Rust. It runs language, speech and vision models on your own machine (tran
> L152: **As a server.** `kjarni serve` speaks OpenAI's API (chat, completions, embeddings, audio transcriptions and speec
> L154: **For AI agents.** `kjarni mcp` gives Claude Code, Cursor and other MCP clients local tools: search a folder (docu

## 星数曲线

```mermaid
xychart-beta
    title "kjarni-ai/kjarni 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 38 --> 52
    line [39, 41, 43, 44, 45, 46, 47, 50, 51, 51]
```

2026-11-27 39 → 2026-12-20 51（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `040756844de9` · [字段定义](../../DATASET.md)*
