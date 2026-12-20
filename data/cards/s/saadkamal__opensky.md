# saadkamal/opensky

⭐ 6,105 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/saadkamal/opensky) · [官网](https://saadkamal.github.io/opensky/) · 个人维护

**开源桌面 AI agent：语音/文字控制 macOS、Windows、Linux 桌面**

免费的 Electron 桌面 agent，用户通过语音或文字指示它打开应用、定位按钮、点击、滚动和跨窗口输入。接入方式包括 ChatGPT 账号登录、粘贴 OpenAI/Google/OpenRouter/DeepSeek 等 API key、连接 Ollama/vLLM 等 OpenAI 兼容自建服务器，或在本地运行模型（一次 1.9 GB 下载）。Mac 和 Windows 默认在本机完成语音转文字；发送、购买、删除等操作前需用户确认；支持 74 种语言文档与多语言界面。以各平台安装包（.dmg/.exe/AppImage）发布，MIT 许可，支持从源码构建。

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

- 语音或文字控制桌面：打开应用、指向按钮、点击、滚动、输入
- 四类模型接入：ChatGPT 账号、API key、OpenAI 兼容自建服务器（Ollama/vLLM 等）、本地模型
- Mac/Windows 语音在本机转文字；操作前确认机制与逐次审批选项
- 本地控件匹配可跳过截图发送；提供 show numbers 编号选择控件

## 适用场景

- 语音或文字指挥 agent 帮我操作桌面应用和窗口
- 用本地模型离线控制电脑，数据不出本机
- 复用已有 ChatGPT 套餐或 API key 驱动桌面自动化
- 多语言环境下用自己的语言发出桌面指令

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Opensky is a free AI desktop agent for macOS, Windows and Linux.** Tell it what to do by voice or text. It can ope
> L64: |**Use an API key**|Paste a key from OpenAI, Google, OpenRouter, Vercel, DeepSeek or TrustedRouter. Opensky recogni
> L65: |**Connect your own server**|Enter the address of Ollama, MonstarX Studio, LM Studio, vLLM, Azure OpenAI or anythin

## 星数曲线

```mermaid
xychart-beta
    title "saadkamal/opensky 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 0 --> 6681
    line [345, 1321, 4598, 5569, 6105]
```

2026-12-16 345 → 2026-12-20 6,105（+5,760）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e154e503573f` · [字段定义](../../DATASET.md)*
