# rongxinzy/RongxinAI

⭐ 82 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/rongxinzy/RongxinAI) · [官网](https://www.rongxzyai.com) · 组织维护 · 中文 README

**本地优先的桌面 AI Agent：聊天工具派任务、可跑本地 GGUF 模型**

基于 Electron 的桌面 AI Agent（中文名知远，英文发行名 Seriya），采用 BYOK 模式接入 DeepSeek、OpenAI、Anthropic、OpenRouter 等 OpenAI 兼容端点，密钥存于系统钥匙串；内置 llama.cpp 运行时（仅 Windows x64 CUDA 安装包，需 NVIDIA GPU、无 CPU 回退）或连接 Ollama 等本地服务器。Agent 可读写文件、执行命令、经 Playwright 操作浏览器，生成 PPT/Word/PDF/Excel；任务可从微信、企业微信、钉钉、飞书、QQ 与邮件派发。提供工具执行审批模式，会话与配置本地存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 接入多家云端 API，密钥本地加密存储
- 内置 llama.cpp 本地推理（模型市场选 GGUF 与量化，可调上下文/GPU/线程）
- 读写文件、执行命令、Playwright 浏览器操作，输出 PPT/Word/PDF/Excel
- 从微信/飞书/钉钉等聊天应用派发任务，支持定时重复任务与 MCP 扩展

## 适用场景

- 在聊天工具里给桌面 Agent 派活并审批其操作
- 用本地 GGUF 模型在不依赖云端的情况下执行 Agent 任务
- 自然语言生成演示文稿、文档或表格文件

## 场景标签

`AI 助手` `浏览器自动化` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The open-source, local-first desktop AI agent — bring your own API key (BYOK), run GGUF models locally on Windows C
> L29: - 🔑 **Bring Your Own API Key (BYOK)** — connect DeepSeek, OpenAI, Anthropic, OpenRouter, or any OpenAI-compatible A
> L30: - 💻 **Runs local models** — browse a model marketplace, pick a GGUF model & quantization, tune context / GPU / thre

## 星数曲线

```mermaid
xychart-beta
    title "rongxinzy/RongxinAI 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-16", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 73 --> 173
    line [162, 163, 164, 165, 88, 81, 82, 82]
```

2026-11-27 162 → 2026-12-26 82（-80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `564e04090121` · [字段定义](../../DATASET.md)*
