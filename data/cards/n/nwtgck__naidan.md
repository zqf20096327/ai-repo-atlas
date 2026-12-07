# nwtgck/naidan

⭐ 47 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/nwtgck/naidan) · [官网](https://naidan.pages.dev/) · 个人维护

**浏览器内即开即用的本地 AI 聊天/生成应用，支持 file:// 离线运行**

Naidan 是一个本地优先的浏览器端 AI 应用：无需安装服务进程，可直接以 file:// 打开 HTML 运行，在浏览器内通过 WebGPU 加载 GGUF 模型生成文本、图像与语音，并提供语音克隆 TTS；也可连接 OpenAI 兼容 API 或 Ollama。数据存于浏览器（OPFS/LocalStorage），通过 CSP allowlist 控制外部连接，提供 standalone zip、静态托管、便携二进制与在线版四种运行方式。README 声明代码大部分由 GPT/Gemini/Claude 生成、人工审查较少。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内直接运行 GGUF 模型（含 100GB+ 模型），无需推理服务器
- 支持文本、图像、语音生成及参考音频语音克隆
- 四种运行方式：file:// 独立包、静态托管、便携二进制、在线版
- 面向 AI Agent 的浏览器沙箱 Shell，可执行类 Unix 命令与 Git

## 适用场景

- 在不安装任何后台进程的前提下在本地使用 LLM
- 离线环境下进行文本/图像/语音生成
- 连接本地 Ollama 或 OpenAI 兼容推理服务器作为统一聊天前端
- 为 AI Agent 提供浏览器内的沙箱命令行环境

## 场景标签

`聊天机器人` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L9: A privacy-focused, local-first AI app. Run models on your device, directly in your browser, or connect to OpenAI-com
> L119: - **On-Device AI**: Generate text, images, and speech on your device, directly in your browser. No inference serve
> L120: - **Broad Compatibility**: Connect to **OpenAI-compatible APIs** (such as vLLM, LM Studio, or llama-server) and **

## 星数曲线

```mermaid
xychart-beta
    title "nwtgck/naidan 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-21", "2026-11-28", "2026-12-05", "2026-12-07"]
    y-axis "stars" 41 --> 48
    line [42, 43, 45, 46, 47, 47]
```

2026-11-07 42 → 2026-12-07 47（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `b3e7b5d54d85` · [字段定义](../../DATASET.md)*
