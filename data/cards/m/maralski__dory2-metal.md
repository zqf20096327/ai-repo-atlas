# maralski/dory2-metal

⭐ 10 · Swift · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/maralski/dory2-metal) · 个人维护

**在 Apple silicon Mac 的 GPU 上运行 Nemotron Dory2.0-4B 的本地推理工具**

用 Swift 与 Metal 为单一模型 Dory2.0-4B（40 亿参数推理模型）编写的 Mac 本地推理实现，仅依赖 Apple SDK。提供三件产品：CLI（问答/聊天/管道输入）、兼容 OpenAI/Anthropic/Ollama 三种协议的本地 API 服务器、以及供应用内嵌的 DoryKit Swift 包。每次请求可选 1–4 次中间层循环（k1–k4），在速度与质量间权衡。限制：仅文本、英文为主、一次只处理一个请求、仅支持这一个模型。安装用 Homebrew，需 Apple silicon 与 macOS 14+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- API 服务器兼容 OpenAI（Chat Completions/Responses/Completions）、Anthropic（Messages）与 Ollama 三种协议，支持流式、工具调用与 JSON Schema 输出
- 同一 4 GB 权重按请求选择 1–4 次中间层循环（dory2-4b-k1 到 k4）
- 无 Python/MLX/llama.cpp/Core ML 依赖，仅 Apple SDK
- 提供推测解码、静默神经元跳过、状态快照等加速机制，README 附 MLX 版速度与量化精度对比数据

## 适用场景

- 在 Mac 上通过 CLI 或管道对本地模型提问与聊天
- 给只认识 OpenAI/Anthropic/Ollama 协议的客户端换一个本地地址即可接入
- 用 DoryKit 在 Swift 应用内嵌模型推理
- 用 dory serve 作为 agent 工具的本地模型后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: NVIDIA's Nemotron-Labs **Dory2.0-4B**, a reasoning model of 4 billion parameters, on the GPU of a Mac. Written in Sw
> L7: - **An API server** that speaks OpenAI (Chat Completions, Responses, Completions), Anthropic (Messages) and Ollama, 
> L170: - It runs this model only. For others, use llama.cpp, Ollama or MLX.

## 星数曲线

```mermaid
xychart-beta
    title "maralski/dory2-metal 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 10
    line [3, 5, 9, 9]
```

2026-12-28 3 → 2027-01-02 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d71438172dfc` · [字段定义](../../DATASET.md)*
