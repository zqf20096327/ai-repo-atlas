# Icecubesaad/OpenLLM-Studio

⭐ 63 · Rust · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/Icecubesaad/OpenLLM-Studio) · [官网](https://openllm-studio.vercel.app/) · 个人维护

**给合规场景用户的本地模型桌面端：链式签名的调用凭证与验证**

基于 Tauri + React + Rust 的桌面应用，面向单一受监管的私有 AI 用例：机密文档送本地模型推理，每次模型调用、工具动作与路由决策生成哈希链式签名凭证，可导出 Compliance Passport 并用自带 Verifier CLI 在未见过设备的机器上重放验证。模型库支持从 HuggingFace 搜索下载 GGUF 模型，聊天支持多会话、流式输出与文档附件（PDF/DOCX 等本地解析），Agent 标签页提供计划审批、diff 审查与 MCP 服务器集成。运行前提是已有加载模型的本地推理运行时（Ollama/llama.cpp/vLLM），安装器不负责安装运行时或模型。许可证为 BUSL 1.1，个人与非商用免费，商用需商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 哈希链签名凭证与 Compliance Passport 导出，附带独立验证 CLI
- HuggingFace 集成搜索下载 GGUF 模型，按硬件推荐（经 OpenRouter API）
- Agent 标签页：计划审批、diff 审查、子任务委派与 MCP 服务器一键安装
- 多后端运行时配合：llama.cpp 按需下载二进制，兼容 Ollama/vLLM 与云端点

## 适用场景

- 把机密文档交给本地模型处理并留存可审计的调用证据
- 在干净机器上验证凭证链与合规护照
- 本地 GGUF 模型的下载、管理与多会话聊天
- 给项目配置带审批机制的 Agent 与 MCP 工具

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L30: OpenLLM Studio is a desktop app for **one regulated private-AI use case**. A confidential document goes to a local 
> L126: **Runtime prerequisite:** you need a local inference runtime — Ollama, llama.cpp or vLLM — **already running with 
> L252: - **AI Runtime**: llama.cpp (on-demand download)

## 星数曲线

```mermaid
xychart-beta
    title "Icecubesaad/OpenLLM-Studio 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 61 --> 64
    line [62, 63, 62, 63, 63]
```

2026-10-27 62 → 2026-11-29 63（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c79c1b42a3a7` · [字段定义](../../DATASET.md)*
