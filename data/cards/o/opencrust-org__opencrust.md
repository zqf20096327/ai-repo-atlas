# opencrust-org/opencrust

⭐ 151 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/opencrust-org/opencrust) · 组织维护

**Rust 编写的多渠道个人 AI 助手运行时框架**

以单个 16 MB 二进制提供的 AI agent 框架：将 LLM 助手接入 Telegram、Discord、Slack、WhatsApp、LINE、微信、iMessage、MQTT 等 9 种渠道，内置网关与 Web/Terminal 聊天界面。支持 15 家 LLM 提供商（含 Ollama/vLLM 本地运行时）、MCP 工具接入、文档 RAG（混合检索+引用）、Markdown 技能文件与跨会话自学习技能、多 agent 路由编排。安全机制含 AES-256-GCM 凭据加密、认证默认开启、注入检测与 token 预算。安装方式为安装脚本或 Rust 1.98+ 源码编译，另有预编译二进制。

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

- 16 MB 单二进制，9 种消息渠道接入，空闲内存 13 MB
- 支持 15 家 LLM 提供商与 Ollama/vLLM 本地模型
- MCP 工具接入（Stdio/HTTP）与文档 RAG 自动引用
- Markdown 技能文件、跨会话自学习与技能生命周期管理

## 适用场景

- 在 Telegram/微信/Discord 等渠道部署个人 AI 助手
- 接入本地 Ollama/vLLM 模型搭建私有助手
- 通过 RAG 让助手回答自己文档中的问题
- 定义多个命名 agent 并在它们之间路由任务

## 场景标签

`Agent 框架` `AI 助手` `聊天机器人` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The secure, lightweight open-source AI agent framework.
> L27: A single 16 MB binary that runs your AI agents across Telegram, Discord, Slack, WhatsApp, WhatsApp Web, LINE, WeCha
> L94: |**LLM providers**|15|

## 星数曲线

```mermaid
xychart-beta
    title "opencrust-org/opencrust 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-21", "2026-12-22", "2026-12-26", "2027-01-02"]
    y-axis "stars" 147 --> 152
    line [148, 149, 150, 151, 150, 150]
```

2026-12-04 148 → 2027-01-02 150（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `cb0addd211a0` · [字段定义](../../DATASET.md)*
