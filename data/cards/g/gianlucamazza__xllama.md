# gianlucamazza/xllama

⭐ 168 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/gianlucamazza/xllama) · [官网](https://huggingface.co/collections/gianlucamazza/xllama-gguf-models-run-on-xbox-series-s-6aca0b32275cbe99dbf02d89) · 组织维护

**在 Xbox Series X|S 上运行本地大模型并开放局域网 API 的应用**

MIT 许可的独立开源项目（非微软或 Ollama 官方），把 llama.cpp 推理带到 Xbox Series X|S：提供 Developer Mode 侧载版与 Microsoft Store 精简版两个发行形态。Developer Mode 版包含手柄多轮聊天、局域网 OpenAI 兼容 API（默认关闭、无认证）与 SD-Turbo 图像生成；CPU 与 D3D12 GPU 两种推理后端，模型以 GGUF 等格式按需从第三方下载，包内不含模型。附带可复现的基准测试流程与实验性端侧微调。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp 推理运行在 Xbox 主机 CPU 与 D3D12 GPU 后端上
- 局域网 OpenAI 兼容 API 与原生 Ollama 路由（/api/chat 等），支持流式 tool_calls
- SD-Turbo 图像生成，模型目录内嵌测速数据且图表由提交的运行结果生成
- 提供无需主机的 Linux CLI 前端与端侧 last-block 微调实验功能

## 适用场景

- 在 Xbox 主机上离线跑本地小模型进行多轮对话
- 把主机作为局域网内的 OpenAI/Ollama 兼容推理端点
- 为客户端应用在主机上接入图像生成
- 在游戏主机平台上复现并追踪推理基准数据

## 场景标签

`推理引擎` `图像生成` `模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L3: xllama is a free, MIT-licensed open-source project for running local language models on Xbox Series X|S. It comes in
> L64: - **LAN API** — OpenAI-compatible and native Ollama chat (`/api/chat`, `/api/generate`, `/api/ps`) on your local ne

## 星数曲线

```mermaid
xychart-beta
    title "gianlucamazza/xllama 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 90 --> 175
    line [97, 98, 99, 100, 101, 102, 104, 107, 110, 112, 113, 114, 132, 146, 157, 166, 168]
```

2026-12-02 97 → 2026-12-31 168（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ef174b5eaf35` · [字段定义](../../DATASET.md)*
