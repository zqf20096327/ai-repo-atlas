# yuuichieguchi/Phollama

⭐ 58 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yuuichieguchi/Phollama) · 个人维护

**单二进制本地 LLM 推理服务器与桌面应用：超内存运行 MoE 模型**

Phollama 是以单个 C++20 可执行文件和原生桌面应用分发的本地 LLM 服务器：llama.cpp 后端读取 GGUF、Hugging Face SafeTensors 与 Ollama manifests，PHOTON 后端运行 .phuf/.photon 格式模型。核心机制是零 swap 的 Direct-I/O 专家流式加载、加载时混合精度量化与持久磁盘 KV 缓存，使 30B 到 475B+ MoE 模型可在 16–32 GB 内存的 Mac 与 12–24 GB 独显上运行。提供嵌入式 Web UI、终端 TUI/chat、SSH 远程会话、MCP 客户端/服务器及 OpenAI/Anthropic/Ollama 兼容 API。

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

- 零 swap Direct-I/O 专家缓存，在 16–32 GB 内存设备上流式加载超内存 MoE 权重
- 零转换加载 GGUF、SafeTensors、MLX 4-bit 与 Ollama manifests
- 单 C++20 二进制内嵌 Web UI，另提供 macOS/Linux/Windows 桌面应用
- 提供 OpenAI/Anthropic/Ollama 兼容 API 与 MCP 客户端/服务器，可接入编程 agent

## 适用场景

- 在低内存 Mac 或消费级 GPU 上本地运行超过 RAM 的大号 MoE 模型
- 为 Claude Code、Cursor 等编程 agent 提供本地推理服务
- 离线环境下通过桌面应用、浏览器或终端聊天

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Phollama runs language models locally from a single C++20 executable or native Desktop App. Chat in the Desktop App,
> L11: The llama.cpp backend loads GGUF files, supported Hugging Face SafeTensors directories and Ollama manifests. The PH
> L22: - **Single C++20 binary + native Desktop App, ready for coding agents**: Ships an embedded Web UI, lightweight nati

## 星数曲线

```mermaid
xychart-beta
    title "yuuichieguchi/Phollama 星数(近 14 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 0 --> 63
    line [5, 6, 7, 8, 12, 15, 37, 39, 42, 43, 51, 57, 58, 58]
```

2026-12-09 5 → 2026-12-28 58（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7a5482a6e488` · [字段定义](../../DATASET.md)*
