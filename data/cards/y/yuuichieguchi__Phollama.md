# yuuichieguchi/Phollama

⭐ 67 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yuuichieguchi/Phollama) · 个人维护 · 中文 README

**单二进制本地 LLM 推理服务器，支持超内存运行 MoE 模型**

以单个 C++20 可执行文件或原生桌面应用形式在本地运行语言模型，内嵌 Web UI，提供 CLI/TUI 终端聊天与 HTTP 服务器。llama.cpp 后端读取 GGUF、Hugging Face SafeTensors 目录与 Ollama manifests，PHOTON 后端运行 .phuf/.photon 格式模型。通过 Direct-I/O 专家缓存、异步 PCIe DMA、加载时混合精度量化、磁盘 KV 缓存等机制在 16-32 GB 内存设备上以零 swap 方式流式运行 30B-475B+ MoE 模型。提供 OpenAI/Anthropic/Ollama 兼容 API 与 MCP 客户端/服务器。安装脚本覆盖 macOS/Linux/Windows。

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

- 单 C++20 二进制内嵌 Web UI，含 macOS/Linux/Windows 原生桌面应用
- 零 swap Direct-I/O 专家流式加载，超出内存的 MoE 权重可从外置 SSD 运行
- 零转换读取 GGUF、SafeTensors、MLX 4-bit 与 Ollama manifests
- 提供 OpenAI/Anthropic/Ollama API 与 MCP 客户端/服务器，可连接编码 agent

## 适用场景

- 在 16-32 GB 内存 Mac 上本地运行超出内存容量的大模型
- 搭建本地 HTTP 服务器供 Claude Code、Cursor 等编码 agent 连接
- 离线环境下通过终端或浏览器与本地模型对话
- 通过 SSH 连接远程主机运行并管理模型会话

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: Phollama runs language models locally from a single C++20 executable or native Desktop App. Chat in the Desktop App,
> L11: The llama.cpp backend loads GGUF files, supported Hugging Face SafeTensors directories and Ollama manifests. The PH
> L22: - **Single C++20 binary + native Desktop App, ready for coding agents**: Ships an embedded Web UI, lightweight nati

## 星数曲线

```mermaid
xychart-beta
    title "yuuichieguchi/Phollama 星数(近 16 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 73
    line [5, 6, 7, 8, 12, 15, 37, 39, 42, 43, 51, 57, 58, 65, 66, 67]
```

2026-12-09 5 → 2027-01-01 67（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `dcfd004df084` · [字段定义](../../DATASET.md)*
