# terencela/spacedive

⭐ 14 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/terencela/spacedive) · 个人维护

**macOS 语音控制的电脑操作 Agent：说话即执行任务**

面向 Mac 用户的开源语音 Agent：按住 ⌃Space 说出任务后，在任意应用中点击、输入、选菜单、按快捷键完成操作，并通过读取屏幕控件文本来理解界面。支持 OpenRouter、Gemini、ChatGPT 订阅或本地模型，无模型时仍可执行即时命令；发送、删除等风险步骤前会暂停等待确认。提供 DMG 安装包、终端一行安装脚本与源码构建，并可通过 MCP 供 Claude Code、Cursor 等外部 Agent 调用。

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

- 按住 ⌃Space 语音下单，读取屏幕为文本以驱动任意 Mac 应用操作
- 六种运行模式（Hands on/Hands off/Rehearse/Guide/Live/Local）
- 风险步骤前暂停确认，⌃Space 或 Esc 随时停止
- spacedive mcp 暴露 run_task/screenshot/controls 等工具供外部 Agent 调用

## 适用场景

- 语音口令完成跨应用任务：归档邮件、查车次并短信告知
- 不用鼠标让 Mac 按指令打开应用、搜索网站、写日程
- 通过 Claude Code 或 Cursor 委派本机任务给 Spacedive
- 完全本地模式（Ollama）执行不外发的语音任务

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c0db783bcc14` · [字段定义](../../DATASET.md)*
