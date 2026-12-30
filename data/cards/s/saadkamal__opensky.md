# saadkamal/opensky

⭐ 9,701 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/saadkamal/opensky) · [官网](https://saadkamal.github.io/opensky/) · 个人维护

**语音/文本控制桌面操作的跨平台开源 AI 桌面代理**

基于 Electron 的 AI 桌面代理，覆盖 macOS、Windows 和 Linux。用户通过语音或文本指示其打开应用、指向按钮、点击、滚动和输入。模型接入方式四种：登录 ChatGPT 账号、使用自有 API key（OpenAI、Google、OpenRouter、DeepSeek 等）、本地私有模型（1.9 GB 下载，Mac/Windows）、或连接自建服务器（Ollama、LM Studio、vLLM 等兼容 OpenAI API 的端点）。默认本地语音转文字；发送、购买、删除等操作前需用户确认；支持按编号选控件、保存重复工作流、开机自启与后台自动更新。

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
- 四种模型接入：ChatGPT 登录、自有 API key、本地私有模型、自建服务器
- 本地语音识别默认开启，发送/购买/删除等动作前请求确认
- 支持保存工作流重复执行、按编号选择控件、74 种语言文档

## 适用场景

- 不碰鼠标键盘，用语音操作桌面应用完成购物比价
- 完全离线环境用本地模型控制电脑，数据不出本机
- 把每天重复的页面搜索步骤存成工作流一键执行
- Linux（Hyprland/GNOME/niri/Sway）桌面上的语音控制代理

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Opensky is a free AI desktop agent for macOS, Windows and Linux.** Tell it what to do by voice or text. It can ope
> L64: |**Use ChatGPT**|Sign in with the account you have. Requests count toward your plan. Best for most people.|
> L67: |**Connect your own server**|Enter the address of Ollama, MonstarX Studio, LM Studio, vLLM, Azure OpenAI or anythin

## 星数曲线

```mermaid
xychart-beta
    title "saadkamal/opensky 星数(近 14 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 10636
    line [345, 1321, 4598, 5569, 6105, 6524, 7045, 7402, 7817, 8107, 8474, 8778, 9136, 9701]
```

2026-12-16 345 → 2026-12-30 9,701（+9,356）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bb9f12fb08a7` · [字段定义](../../DATASET.md)*
