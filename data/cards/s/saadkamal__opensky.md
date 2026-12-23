# saadkamal/opensky

⭐ 7,402 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/saadkamal/opensky) · [官网](https://saadkamal.github.io/opensky/) · 个人维护

**语音/文本控制桌面操作的开源 AI 桌面代理（macOS/Windows/Linux）**

基于 Electron 的桌面代理，用户通过语音或文本指令让程序打开应用、指向按钮、点击、滚动和输入。支持三种接入方式：登录 ChatGPT 账号、粘贴 API key（OpenAI/Google/OpenRouter/DeepSeek 等）、或连接本地/自建服务器（Ollama、vLLM、LM Studio 等兼容 OpenAI API 的端点）。Mac 与 Windows 默认本地语音识别；发送/购买/删除等操作前弹出确认；本地优先匹配窗口控件以减少截图发送。提供 .dmg/.exe/AppImage 安装包，MIT 许可。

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
- 多种模型接入：ChatGPT 登录、API key、Ollama/vLLM 等本地服务器
- Mac/Windows 默认本地语音识别，本地路径无需账号
- 敏感操作（发送/购买/删除）前需确认，可配置逐次审批

## 适用场景

- 不碰鼠标让 AI 打开应用、点按钮、填网页表单
- 购物场景中按语音指令查找商品、核对评论、加入购物车
- 全本地运行控制桌面，数据不出本机
- 把日常重复的桌面操作保存为工作流

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Opensky is a free AI desktop agent for macOS, Windows and Linux.** Tell it what to do by voice or text. It can ope
> L62: |**Use ChatGPT**|Sign in with the account you have. Requests count toward your plan. Best for most people.|
> L64: |**Use an API key**|Paste a key from OpenAI, Google, OpenRouter, Vercel, DeepSeek or TrustedRouter. Opensky recogni

## 星数曲线

```mermaid
xychart-beta
    title "saadkamal/opensky 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 8107
    line [345, 1321, 4598, 5569, 6105, 6524, 7045, 7402]
```

2026-12-16 345 → 2026-12-23 7,402（+7,057）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `780379398df6` · [字段定义](../../DATASET.md)*
