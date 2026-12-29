# terencela/spacedive

⭐ 14 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/terencela/spacedive) · 个人维护

**Mac 语音电脑操作代理：说一句话即跨应用执行任务**

面向 Mac 用户的开源语音代理：按住 ⌃Space 说出任务，应用读取屏幕控件文本、选择最直接的入口（应用命令/菜单/快捷键/点击）并执行，跨任何应用与网站工作；高风险操作（发送/删除/支付）先请求确认，移动鼠标即接管，⌃Space/Esc 随时停止。模型可选 OpenRouter、Gemini、ChatGPT 计划或本机模型，Instant 命令完全跳过模型。以 DMG、一行脚本或源码方式安装，需 macOS 14 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读屏幕为文本而非流式视频，截图仅作回退
- 六种运行模式：Hands on/Hands off/Rehearse/Guide/Live/Local
- Instant 命令（滚动/切标签/按键/开应用）无需模型与密钥
- 高风险步骤先确认，密钥存于 macOS Keychain，无遥测

## 适用场景

- 用语音在邮件、日历、提醒事项中完成收发与录入
- 跨应用操作：打开 Safari/LinkedIn 并站内搜索
- 让 Agent 指点软件用法而不代点（Guide 模式）
- 全程本机模型运行、数据不出机（Local 模式）

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: Spacedive is a voice agent for your Mac. Hold ⌃Space, say what you want, let go: it clicks, types, picks menus and 
> L22: |Controls your computer|✓|Clicks, types, scrolls, drags, picks menus and presses shortcuts in the app in front|

## 星数曲线

```mermaid
xychart-beta
    title "terencela/spacedive 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-26", "2026-12-29"]
    y-axis "stars" 9 --> 15
    line [10, 12, 13, 14, 14]
```

2026-12-18 10 → 2026-12-29 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a6ff0b08e0c6` · [字段定义](../../DATASET.md)*
