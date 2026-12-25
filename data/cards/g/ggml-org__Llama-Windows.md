# ggml-org/Llama-Windows

⭐ 737 · C# · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ggml-org/Llama-Windows) · [官网](https://llama.app) · 组织维护

**Windows 系统托盘一键运行本地 LLM 的桌面客户端**

面向 Windows 11 用户的本地 LLM 客户端，是 Llama for Mac 的 WinUI 3 移植。从系统托盘浏览推荐模型并从 Hugging Face Hub 下载 GGUF 模型，自动获取或复用 llama.cpp 的 llama.exe，通过本地 llama serve 进程与 REST API 交互；支持多模型驻留内存并按 LRU 自动卸载，预留 1 GiB 内存余量。提供 Alt+Space 呼出的 Spotlight 式聊天浮层、基于 GGUF 元数据的上下文长度/内存估算、INI 文件逐模型覆盖 llama.cpp 参数，无遥测，推理全部本地进行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托盘图标 + Alt+Spotlight 浮层的一键本地模型聊天
- 管理本地 llama serve 进程，多模型驻留并按 LRU 自动卸载
- 按 GGUF 元数据估算各上下文选项的内存占用
- INI 文件逐模型覆盖 llama.cpp 高级参数，未知参数自动回退并警告

## 适用场景

- 在 Windows 上不写命令行就能下载并本地运行 GGUF 模型
- 在任意应用中按快捷键呼出浮层与本地模型对话
- 按机器内存容量精细调各模型的上下文长度

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: Llama runs llama.cpp models locally on Windows 11. It's a WinUI 3 port of Llama for Mac.
> L21: 1. Click the Llama tray icon to open its borderless, Mica-backed flyout. Llama uses a compatible `llama.exe` if it 
> L37: Llama manages a local `llama serve` process and talks to it through its REST API. By default, the server can keep m

## 星数曲线

```mermaid
xychart-beta
    title "ggml-org/Llama-Windows 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 504 --> 758
    line [525, 533, 542, 545, 551, 558, 571, 575, 587, 598, 608, 616, 633, 641, 646, 654, 661, 671, 676, 693, 697, 700, 711, 720, 724, 733, 737]
```

2026-11-26 525 → 2026-12-25 737（+212）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d684b03bbeb6` · [字段定义](../../DATASET.md)*
