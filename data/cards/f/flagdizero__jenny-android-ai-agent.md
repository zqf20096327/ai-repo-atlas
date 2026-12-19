# flagdizero/jenny-android-ai-agent

⭐ 135 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/flagdizero/jenny-android-ai-agent) · [官网](https://jenny.flagdizero.com) · 个人维护

**运行在 Android 手机上的 local-first 个人 AI agent**

内嵌 Python 运行时的 Android 应用：提供永久设备端记忆（Markdown 存储、14 天可撤销）、定时与主动消息的前台服务、按对话请求自写 Android mini-app、笔记/wiki 编译（[[wikilinks]] 卡片板）、经真实 WebView 的网页搜索，以及可选的 HOME 启动器形态。API key 由用户自备，或指向本机 Ollama/LM Studio 实现全离线循环。仅侧载 APK（foss/play 两个构建），无商店、无遥测，AGPL-3.0；README 自列限制：非完整启动器、搜索仅 Bing、mini-app 不支持 OAuth 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 永久设备端记忆，Markdown 存储，每轮改动 14 天内可撤销
- 自写 Python mini-app 并装入独立应用网格，函数可被 agent 与 cron 调用
- BYOK 支持 40+ 提供商，或经 Ollama/LM Studio 全离线运行
- 替代点击操作可用其他应用：屏幕悬浮控件、密码输入框始终拒绝

## 适用场景

- 在手机上运行一个数据不出设备的个人 AI 助手
- 让 agent 定时总结周报并主动推送提醒
- 对话描述需求，让 agent 自动生成记录类小应用
- 把对话界面当作 Android 主屏启动器使用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L25: ## An AI agent that runs on your phone, not in someone's cloud
> L47: - **The model provider is your choice, and it is optional.** Point Jenny at Ollama or
> L83: **🛠️ It writes its own Android mini-apps.** Describe one in chat — "something to track my

## 星数曲线

```mermaid
xychart-beta
    title "flagdizero/jenny-android-ai-agent 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 126 --> 136
    line [129, 128, 127, 128, 129, 130, 131, 133, 134, 135, 135]
```

2026-11-20 129 → 2026-12-19 135（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c4a9fe08fad2` · [字段定义](../../DATASET.md)*
