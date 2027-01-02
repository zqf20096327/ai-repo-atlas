# gianlucamazza/xllama

⭐ 172 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gianlucamazza/xllama) · [官网](https://huggingface.co/collections/gianlucamazza/xllama-gguf-models-run-on-xbox-series-s-6aca0b32275cbe99dbf02d89) · 个人维护

**在 Xbox Series X|S 开发者模式上本地运行语言模型**

MIT 许可的独立开源项目，将 llama.cpp（GGUF）推理带到 Xbox Series X|S 主机，提供 UWP 开发者模式应用与 Linux CLI 两个前端。应用含多轮手柄聊天界面、局域网 OpenAI 兼容 API 与原生 Ollama 端点（默认关闭、无认证）、SD-Turbo 图像生成及实验性设备端微调。模型不含在包内，首次使用需联网下载；多数模型上下文上限 2048 token，单次处理一个请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU（llama.cpp）与 D3D12 GPU 双推理后端，附带可复现基准数据
- 局域网 OpenAI 兼容 API 与 Ollama 原生端点（/api/chat、/api/pull 等）
- 支持工具调用（客户端执行）与 embeddings、图像生成
- SD-Turbo 图像生成，源自 Stability AI

## 适用场景

- 在 Xbox 开发者模式主机上离线聊天与文本生成
- 把主机作为局域网内的本地推理端点接入 OpenAI/Ollama 客户端
- 在主机上测量不同 GGUF 模型的吞吐与内存

## 场景标签

`推理引擎` `图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: xllama is a free, MIT-licensed open-source project for running local language models on Xbox Series X|S. It comes in
> L64: - **LAN API** — OpenAI-compatible and native Ollama chat (`/api/chat`, `/api/generate`, `/api/ps`) on your local ne

## 星数曲线

```mermaid
xychart-beta
    title "gianlucamazza/xllama 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 92 --> 179
    line [99, 100, 101, 102, 104, 107, 110, 112, 113, 114, 132, 146, 157, 166, 168, 172, 172]
```

2026-12-04 99 → 2027-01-02 172（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f1fb7d23059b` · [字段定义](../../DATASET.md)*
