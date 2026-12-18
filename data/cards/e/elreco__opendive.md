# elreco/opendive

⭐ 68 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/elreco/opendive) · [官网](https://elreco.github.io/opendive/) · 个人维护

**开源桌面语音/文本 Agent：跨应用执行操作，替代 OpenAI Skydive**

面向 Windows、macOS 和 Linux 的开源桌面控制 Agent，用户以语音或文字下达任务，由其读取窗口、点击控件、切换应用并输入内容。简单命令在本地直接执行，较长任务可接入 ChatGPT（经 Codex）、Gemini Live、OpenRouter API，或用本地 Ollama 与 Whisper 完全离线运行。提供安装包（Windows 为未签名安装包，macOS 为临时签名、无公证），也可用 Node.js 24 从源码构建；内置本地 MCP server 供编码 Agent 接入，动作执行前需逐组审批，模拟模式可预览动作而不执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音或文字跨应用控制：读窗口、点击、切换应用、输入回复
- 多连接方式：Codex/ChatGPT、Gemini Live、OpenRouter API 或本地 Ollama+Whisper 离线运行
- 内置本地 MCP server（stdio 客户端），每张屏幕图像与桌面动作需单独审批
- 模拟模式预览动作、会话活动可查最近 50 条请求及耗时与费用

## 适用场景

- 用一句话完成筛选订单、填费用表、起草邮件这类跨应用任务
- 离线环境下用本地视觉模型和 Whisper 在本机处理屏幕问答
- 把桌面作为 MCP 工具接入编码 Agent 使用

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7: OpenDive is a free, open-source desktop agent for **Windows, macOS and Linux**. Ask it to work across the apps you a
> L93: OpenDive is an independent open-source alternative to OpenAI Skydive. You choose the model, speech engine and shari


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f32653094899` · [字段定义](../../DATASET.md)*
