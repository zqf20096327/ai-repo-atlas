# Lucki74/draggy

⭐ 18 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Lucki74/draggy) · [官网](https://draggy.org) · 个人维护

**本地运行的桌面 AI 助手与编码代理，覆盖三大系统**

Draggy 是运行于 Windows/macOS/Linux 的桌面应用，在本机运行 AI 模型并将其用作编码代理：打开项目文件夹后，代理读取代码、编辑文件并执行命令，每次编辑以可撤销的 diff 呈现。模型经由内嵌 llama.cpp 运行 GGUF 权重，按硬件自动推荐并下载；代理命令默认在沙箱（WSL 容器或 Debian 虚拟机）中执行且默认无网络。同一应用还提供聊天、网页搜索、语音、图像生成等功能，支持接入已有的 ChatGPT/Claude 计划或 Ollama 等外部服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内嵌 llama.cpp 运行本地 GGUF 模型，支持 CUDA/Metal/Vulkan 加速
- 代理命令默认在沙箱内执行，五级权限模式，编辑以可撤销 diff 呈现
- 提供 572 个内置技能、MCP 服务器支持及定时 Routines
- 无账户、无遥测；draggy acp 可接入 Zed 等 ACP 编辑器

## 适用场景

- 在本地模型上运行编码代理修改项目代码
- 通过聊天、深度研究与文档生成完成日常任务
- 让代理命令在沙箱中安全执行以保护项目与系统
- 在 Zed 等编辑器中通过 ACP 调用同一代理

## 场景标签

`编码 Agent` `AI 助手` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L15: Draggy is a desktop app that runs AI models on your own computer and uses them as a coding agent. You open a projec
> L21: - Local models need no setup. Draggy suggests a GGUF model that fits your hardware, downloads it and runs it throug
> L24: - You can still use a ChatGPT or Claude plan you already pay for, an API key, or a server you already run such as O

## 星数曲线

```mermaid
xychart-beta
    title "Lucki74/draggy 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-20", "2026-12-25", "2026-12-28"]
    y-axis "stars" 6 --> 19
    line [7, 10, 11, 13, 14, 15, 16, 17, 18]
```

2026-11-22 7 → 2026-12-28 18（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c644c42167be` · [字段定义](../../DATASET.md)*
