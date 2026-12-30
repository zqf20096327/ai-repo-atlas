# Lucki74/draggy

⭐ 18 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Lucki74/draggy) · [官网](https://draggy.org) · 个人维护

**本地运行的桌面 AI 助手与编码 agent，无需账号**

Draggy 是一个桌面应用，在本机运行 AI 模型并将其用作编码 agent：打开项目文件夹后，agent 读取代码、编辑文件并执行命令，每次编辑以可撤销的 diff 呈现。同一应用还支持聊天、网页浏览、语音和图像生成。模型通过内嵌 llama.cpp 运行 GGUF 权重，支持 CUDA/Metal/Vulkan 加速，也可接入已有 API key、ChatGPT/Claude 订阅或 Ollama、LM Studio 服务器。除 YOLO 模式外，agent 命令在沙箱中运行（Windows 用 WSL 容器，macOS/Linux 用 Debian 虚拟机），提供五种权限模式。提供 Windows/macOS/Linux 安装包，也可用 Node 24 从源码构建。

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

- 内嵌 llama.cpp 运行本地 GGUF 模型，自动按硬件推荐并下载模型
- agent 命令默认在沙箱运行（WSL 容器或 Debian 虚拟机），可撤销 diff
- 572 个内置技能，MCP 服务器，可从 Claude Code 和 Codex 导入技能与配置
- draggy acp 可在 Zed 等支持 ACP 的编辑器中运行同一 agent

## 适用场景

- 在本机用本地模型做代码修改和项目维护
- 不依赖云端、无账号地使用聊天与图像生成
- 在 Zed 等编辑器中接入本地编码 agent

## 场景标签

`编码 Agent` `AI 助手` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L15: Draggy is a desktop app that runs AI models on your own computer and uses them as a coding agent. You open a projec
> L21: - Local models need no setup. Draggy suggests a GGUF model that fits your hardware, downloads it and runs it throug
> L108: You can get installers for Windows (`.exe`), macOS (`.zip`, Apple silicon only) and Linux (`.deb`, `.rpm`, AppImag

## 星数曲线

```mermaid
xychart-beta
    title "Lucki74/draggy 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-20", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 6 --> 19
    line [7, 10, 11, 13, 14, 15, 16, 17, 18, 18]
```

2026-11-24 7 → 2026-12-30 18（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bff3e392763b` · [字段定义](../../DATASET.md)*
