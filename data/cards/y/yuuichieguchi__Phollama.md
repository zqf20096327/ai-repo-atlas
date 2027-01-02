# yuuichieguchi/Phollama

⭐ 67 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yuuichieguchi/Phollama) · 个人维护

**本地 LLM 推理服务器：在 RAM 之外运行大型 MoE 模型**

单二进制 C++20 程序与原生桌面应用，在本地运行语言模型。llama.cpp 后端读取 GGUF、Hugging Face SafeTensors 目录与 Ollama 清单；PHOTON 后端运行 .phuf/.photon 格式模型。通过 Direct-I/O 专家缓存、PCIe DMA、加载时混合精度量化与磁盘 KV 缓存，在不依赖 swap 的情况下流式加载超出 RAM/VRAM 余量的 MoE 权重。提供内嵌 Web UI、终端 TUI、MCP 客户端/服务器，及 OpenAI/Anthropic/Ollama 兼容 API，可接入编码 agent。安装脚本覆盖 macOS/Linux/Windows，Docker 与源码构建另有文档。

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

- 单二进制 C++20 服务器 + 原生桌面应用，内嵌 Web UI
- 零 swap 直读流式加载超出 RAM 的 30B–475B+ MoE 权重
- 零转换读取 GGUF、SafeTensors、MLX 4-bit 与 Ollama 清单
- 提供 OpenAI/Anthropic/Ollama API 与 MCP 客户端/服务器

## 适用场景

- 在 16–32 GB 内存的 Mac 上运行超出内存容量的 MoE 模型
- 为 Claude Code、Cursor 等编码 agent 提供本地推理服务
- 无网络环境下离线聊天

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Phollama runs language models locally from a single C++20 executable or native Desktop App. Chat in the Desktop App,
> L11: The llama.cpp backend loads GGUF files, supported Hugging Face SafeTensors directories and Ollama manifests. The PH
> L22: - **Single C++20 binary + native Desktop App, ready for coding agents**: Ships an embedded Web UI, lightweight nati

## 星数曲线

```mermaid
xychart-beta
    title "yuuichieguchi/Phollama 星数(近 17 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 73
    line [5, 6, 7, 8, 12, 15, 37, 39, 42, 43, 51, 57, 58, 65, 66, 67, 67]
```

2026-12-09 5 → 2027-01-02 67（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e5bc2b4ad0a4` · [字段定义](../../DATASET.md)*
