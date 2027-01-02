# ndnci/bragnan

⭐ 23 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ndnci/bragnan) · [官网](https://www.bragnan.com) · 组织维护

**自托管的私人 AI 助手：记忆、文件、任务、邮件、语音一站式**

一个可自行托管的开源助手，功能覆盖记忆管理、文件与任务、日历与邮件、录音转写、视频会议笔记、多模型对比回答、代码沙箱与浏览器、WASM 应用与 MCP、深度研究等。数据存于用户自己的 PostgreSQL 与卷，可接入 OpenAI、Anthropic、Gemini、Ollama 等模型并提供预算与花费限制。提供单容器 Docker、服务器安装脚本、桌面应用与托管版（Bragnan Cloud），Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆可查看、可修正、可导出，支持私有模式
- 支持 OpenAI/Anthropic/Gemini/Ollama 等多模型接入与模型间 fallback、花费限制
- 从 24 个其他助手导入对话、记忆、技能、自动化等数据
- 代码沙箱、浏览器、语音、22 种聊天应用集成

## 适用场景

- 在自己服务器上搭建私人 AI 助手，掌控数据隐私
- 从 ChatGPT/Claude 等现有助手迁移数据到自托管方案
- 通过本地 Ollama 模型运行不依赖云端的助手

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L39: Bragnan is an assistant you host yourself. It remembers what matters to you, works with your
> L42: to the model providers you connect: hosted ones with your own keys, or Ollama on your own

## 星数曲线

```mermaid
xychart-beta
    title "ndnci/bragnan 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 13
    line [3, 5, 12, 12]
```

2026-12-30 3 → 2027-01-02 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f63a49b8c431` · [字段定义](../../DATASET.md)*
