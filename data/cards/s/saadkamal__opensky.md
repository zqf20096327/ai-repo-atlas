# saadkamal/opensky

⭐ 4,598 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/saadkamal/opensky) · [官网](https://saadkamal.github.io/opensky/) · 个人维护

**语音/文本控制桌面操作的开源 AI agent，支持本地运行**

跨 macOS、Windows、Linux 的免费 AI 桌面 agent：用户以语音或文本下达指令，它打开应用、指向按钮、点击、滚动和输入。提供四种接入方式：ChatGPT 账号登录、本地模型（约 1.9 GB 下载，数据不出本机）、自有 API key（OpenAI/Google/OpenRouter 等）、连接自建服务器（Ollama/vLLM 等兼容 OpenAI API 的后端）。执行发送、购买、删除等操作前需确认，支持按数字选择控件、保存重复工作流。以签名安装包分发，含自动更新与 74 种语言文档。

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

- 语音或文本控制桌面：打开应用、指向按钮、点击、滚动、输入
- 四种 AI 接入：ChatGPT 登录/本地模型/API key/自建 OpenAI 兼容服务器
- 本地优先：语音转文字在本机完成，本地命中控件时可不发送截图
- 执行敏感操作前确认机制，可逐次批准每次点击与按键

## 适用场景

- 不碰鼠标键盘，用语音完成购物比价、加购物车等桌面操作
- 隐私场景下用本地模型离线控制电脑
- 把每天重复的本地命令序列保存为工作流一键复现

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Opensky is a free AI desktop agent for macOS, Windows and Linux.** Tell it what to do by voice or text. It can ope
> L64: |**Use an API key**|Paste a key from OpenAI, Google, OpenRouter, Vercel, DeepSeek or TrustedRouter. Opensky recogni
> L65: |**Connect your own server**|Enter the address of Ollama, MonstarX Studio, LM Studio, vLLM, Azure OpenAI or anythin

## 星数曲线

```mermaid
xychart-beta
    title "saadkamal/opensky 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 5023
    line [345, 1321, 4598]
```

2026-12-16 345 → 2026-12-18 4,598（+4,253）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a7103e8e3d80` · [字段定义](../../DATASET.md)*
