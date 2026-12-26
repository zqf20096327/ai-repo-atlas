# yuuichieguchi/Phollama

⭐ 57 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yuuichieguchi/Phollama) · 个人维护 · 中文 README

**单二进制本地 LLM 推理服务器与桌面应用：在 RAM 之外运行大型 MoE 模型**

以单个 C++20 可执行文件和原生桌面应用形式提供的本地 LLM 服务器：llama.cpp 后端读取 GGUF、Hugging Face SafeTensors 与 Ollama manifest，PHOTON 后端运行 .phuf/.photon 格式模型；通过 Direct-I/O expert 缓存、pinned 异步 PCIe DMA、加载时混合精度量化与持久磁盘 KV cache，将超出 RAM 的 MoE 权重流式加载且零 swap。内嵌 Web UI、终端 TUI/chat、MCP client/server，并暴露 OpenAI/Anthropic/Ollama 兼容 API 供编码 agent 连接。提供 macOS/Linux/Windows 安装脚本，Docker 与源码构建见文档。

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

- 超出 RAM 的 MoE 权重 Direct-I/O 流式加载，Swap +0（16-32 GB Mac、12-24 GB GPU）
- 零转换读取 GGUF、SafeTensors、MLX 4-bit 与 Ollama manifest，含视觉权重
- 单二进制内嵌 Web UI，含 TUI、MCP client/server 与 OpenAI/Anthropic/Ollama API
- 原生桌面应用带 Setup Wizard：选择存储盘、一键下载/切换模型

## 适用场景

- 在 16-32 GB 内存的 Mac 上运行超出内存容量的 30B-475B MoE 模型
- 为 Claude Code、Cursor、Cline 等编码 agent 提供本地推理端点
- 下载模型后在无网络环境下离线对话
- 把已有的 GGUF/SafeTensors/Ollama 模型直接作为服务提供

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Phollama runs language models locally from a single C++20 executable or native Desktop App. Chat in the Desktop App,
> L11: The llama.cpp backend loads GGUF files, supported Hugging Face SafeTensors directories and Ollama manifests. The PH
> L21: - **Single C++20 binary + native Desktop App, ready for coding agents**: Ships an embedded Web UI, lightweight nati

## 星数曲线

```mermaid
xychart-beta
    title "yuuichieguchi/Phollama 星数(近 12 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 62
    line [5, 6, 7, 8, 12, 15, 37, 39, 42, 43, 51, 57]
```

2026-12-09 5 → 2026-12-26 57（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c6caaa52eec7` · [字段定义](../../DATASET.md)*
