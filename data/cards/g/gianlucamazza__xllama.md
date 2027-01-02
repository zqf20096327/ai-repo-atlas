# gianlucamazza/xllama

⭐ 172 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/gianlucamazza/xllama) · [官网](https://huggingface.co/collections/gianlucamazza/xllama-gguf-models-run-on-xbox-series-s-6aca0b32275cbe99dbf02d89) · 个人维护

**在 Xbox Series X|S 上本地运行语言模型的开发者模式应用**

MIT 许可的开源项目，将 llama.cpp（GGUF）移植到 Xbox Series X|S 主机：开发者模式旁加载应用提供多轮聊天、可选的 OpenAI/Ollama 兼容局域网 API（默认关闭、无认证）、SD-Turbo 图像生成与设备端基准测试。共享 C++17 核心带 Linux CLI 与 UWP 两个前端，支持 CPU 与 d3d12 GPU 推理，内置模型目录可按需下载（约 219 MB 至 3.5 GB），并含实验性设备端微调流程。不隶属于 Microsoft 或 Ollama Inc。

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

- llama.cpp（GGUF）在 Xbox 主机 CPU 与 d3d12 GPU 上推理
- 局域网 OpenAI 兼容 API 与 Ollama 原生聊天端点，含 tool calling 与 embeddings
- SD-Turbo 在主机上生成图像
- 基准数据全部来自已提交的运行记录，CI 校验 README 时效

## 适用场景

- 在 Xbox 开发者模式主机上跑本地 LLM 聊天
- 把主机作为局域网内的 OpenAI/Ollama 兼容推理端点
- 在游戏主机平台上做 token/s 与内存基准测试

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `54aaf7d9b044` · [字段定义](../../DATASET.md)*
