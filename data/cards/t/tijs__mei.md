# tijs/mei

⭐ 10 · Swift · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/tijs/mei) · [官网](https://mei.computer/) · 个人维护

**Apple Silicon 上的本地推理服务器：OpenAI 兼容 API 接入应用**

基于 Swift/MLX 的本地推理服务器，在 Apple Silicon Mac 上运行语言模型并提供 OpenAI 兼容的 Chat Completions API，可作为聊天应用、编码 Agent 或自研软件的本地后端。通过 brew 安装，`mei setup` 选择并下载模型，每进程服务一个模型。支持流式输出、原生工具调用、结构化 JSON 输出与图像输入（视觉模型 bundle）。默认仅监听 loopback 且无内置鉴权；可用性与内存需求取决于所选模型（部分模型在 32 GB 机器上测试）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 Chat Completions API，支持流式与 SSE
- 原生工具调用与结构化 JSON 输出
- 提供命名模型 profile 下载（`mei pull`），支持图像输入的视觉 bundle
- 可指向现有兼容 MLX 模型目录；KV 缓存与多模型多进程运行选项

## 适用场景

- 为聊天应用或编码 Agent 提供本地模型后端
- 在无 API key 的本地环境接入 OpenAI 兼容客户端
- 在 Mac 上运行带视觉输入的模型处理图像消息

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Mei is a native Swift/MLX inference server with an OpenAI-compatible API. Use it
> L9: inference runs on your Mac; Mei serves one model per process.
> L99: Mei supports chat completions, streaming, native tool calls, and structured

## 星数曲线

```mermaid
xychart-beta
    title "tijs/mei 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-09", "2027-01-02"]
    y-axis "stars" 2 --> 11
    line [3, 10, 10]
```

2026-10-18 3 → 2027-01-02 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4ae8c8b33dd6` · [字段定义](../../DATASET.md)*
