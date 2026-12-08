# BerkeOS/BerkeOS-WebOS

⭐ 4 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/BerkeOS/BerkeOS-WebOS) · [官网](https://berkeos.github.io/BerkeOS-WebOS/) · 个人维护 · 中文 README

**浏览器里的桌面操作系统，内置 BerkeAI 助手与 BYOM 本地模型**

以纯 HTML/CSS/JavaScript 编写的浏览器端桌面环境：包含窗口管理器、IndexedDB 虚拟文件系统、任务栏/停靠栏、UEFI BIOS、恢复环境与启动链，全部在客户端运行。AI 机制上，BerkeAI 窗口支持流式输出、附件、token 预算管理及多服务商接入；BYOM 支持 Ollama/LM Studio/llama.cpp/vLLM 端点及浏览器内 WebLLM/WebGPU 与 wllama，不捆绑模型。另有语音助手、桌面操作 Agent、全本地文件/剪贴板语义搜索。需 Chromium 浏览器与 Node.js 18+ 本地服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BerkeAI 集成 Groq、Gemini、OpenRouter 等多服务商与流式输出
- BYOM 支持 Ollama/llama.cpp/vLLM 端点及 WebLLM、wllama 浏览器内推理，不捆绑模型
- Berke Recall 全本地计算的自然语言文件/剪贴板搜索，无网络
- 80+ 应用、25+ 游戏、PWA 安装及 Electron 桌面构建

## 适用场景

- 在浏览器中一站式运行桌面应用、游戏与 AI 助手
- 接入自己的本地模型端点，完全离线使用 AI 功能
- 在无服务器环境下体验 BIOS 启动链与虚拟文件系统

## 场景标签

`AI 助手` `语音 Agent` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L25: BerkeOS is a complete desktop environment written in plain HTML, CSS and JavaScript. It has a window manager, a vir
> L31: |BerkeAI is part of the shell: chat, voice, file actions, a command-palette agent, photo search, and your **own loc
> L55: - **Bring your own model (BYOM):** Ollama / LM Studio / llama.cpp / vLLM endpoints, in-browser **WebLLM** (WebGPU) 

## 星数曲线

```mermaid
xychart-beta
    title "BerkeOS/BerkeOS-WebOS 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-07 4 → 2026-12-08 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `168071d912b7` · [字段定义](../../DATASET.md)*
