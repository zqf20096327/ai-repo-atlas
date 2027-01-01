# marceloasl99/local-llm

⭐ 3 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/marceloasl99/local-llm) · 个人维护

**基于 llama.cpp 的跨平台终端本地 GGUF 模型启动器**

面向本地运行 GGUF 模型的跨平台终端启动器，封装 llama-server（llama.cpp）作为推理后端：提供固定框架 TUI（8 主题、/ 命令自动补全、下拉配置菜单）、按硬件档位（4/8/16GB）分级的 Hugging Face 模型目录、CPU/Vulkan/CUDA/Metal 运行时自动调优、硬件与 5-prompt 多模型基准测试、内置 Web UI 与 OpenAI 兼容本地 API（127.0.0.1:18080）。Windows/Linux/macOS 提供 .zip 整合包（含预编译运行时），也可 git clone 源码运行；Intel Mac 需通过 Homebrew 获取运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 llama-server 的 TUI 启动器，8 主题 + / 命令自动补全
- 自动 CPU/GPU 调优：CPU、Vulkan、CUDA、Apple Silicon Metal
- 4/8/16GB 硬件分级模型目录与 5-prompt 多模型基准
- 内置 Web UI 与 OpenAI 兼容本地 API（/v1/chat/completions）

## 适用场景

- 在笔记本上离线运行本地 GGUF 模型对话
- 本地起一个 OpenAI 兼容 API 给自己的脚本/应用调用
- 对比多个本地模型的速度与输出质量
- 按自己电脑的内存/显存档位挑选合适模型

## 场景标签

`推理引擎` `模型评测` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L8: A lightweight cross-platform (**Windows, Linux & macOS**) terminal launcher for running local `.gguf` language model
> L67: - **Built-in Web Browser UI & OpenAI-Compatible Local API**: Always prints clickable URLs (`http://127.0.0.1:18080`
> L121: Every session launched by `run.bat` starts `llama-server.exe` with its built-in **Llama Chat Web UI** enabled (`--

## 星数曲线

```mermaid
xychart-beta
    title "marceloasl99/local-llm 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `f9c22f2a8aab` · [字段定义](../../DATASET.md)*
