# saadkamal/opensky

⭐ 6,524 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/saadkamal/opensky) · [官网](https://saadkamal.github.io/opensky/) · 个人维护

**语音/文字控制桌面操作的开源 AI 代理（macOS/Win/Linux）**

基于 Electron 的桌面代理，用户以语音或文字下指令，代理可打开应用、指向按钮、点击、滚动和跨窗口输入。关键机制：本地先行匹配活动窗口控件以减少截图发送，付款/删除等操作前弹出确认，支持按编号选择控件与保存重复工作流。内置语音转文字，可选 ChatGPT 登录、API key、或 Ollama/vLLM 等本地服务器。提供三平台安装包，MIT 许可，应用内 74 种语言文档与自动更新。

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
- 本地控件匹配，可在不发新截图的情况下指向按钮
- 发送/购买/删除等操作前展示确认，可选逐步批准
- 四种 AI 接入方式：ChatGPT 登录、本地模型、API key、自建 OpenAI 兼容服务器

## 适用场景

- 语音操作电脑完成购物、填表等桌面任务
- 不想让屏幕和语音离开本机时用本地模型运行
- 把日常重复操作保存为工作流一键执行
- Linux（含 Hyprland/GNOME Wayland）上替代仅限 macOS 的商业桌面代理

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Opensky is a free AI desktop agent for macOS, Windows and Linux.** Tell it what to do by voice or text. It can ope
> L64: |**Use an API key**|Paste a key from OpenAI, Google, OpenRouter, Vercel, DeepSeek or TrustedRouter. Opensky recogni
> L65: |**Connect your own server**|Enter the address of Ollama, MonstarX Studio, LM Studio, vLLM, Azure OpenAI or anythin

## 星数曲线

```mermaid
xychart-beta
    title "saadkamal/opensky 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 7141
    line [345, 1321, 4598, 5569, 6105, 6524]
```

2026-12-16 345 → 2026-12-21 6,524（+6,179）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `39f212fc1134` · [字段定义](../../DATASET.md)*
