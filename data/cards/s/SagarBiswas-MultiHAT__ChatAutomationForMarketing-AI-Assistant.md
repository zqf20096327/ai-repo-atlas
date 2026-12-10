# SagarBiswas-MultiHAT/ChatAutomationForMarketing-AI-Assistant

⭐ 37 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/SagarBiswas-MultiHAT/ChatAutomationForMarketing-AI-Assistant) · [官网](https://www.facebook.com/share/v/1PCci8RnYD/) · 个人维护

**用屏幕自动化为 Messenger/WhatsApp 自动生成并回复消息的桌面机器人**

基于 PyAutoGUI 点击预设屏幕坐标、Pyperclip 读取剪贴板聊天内容，调用 Groq API 按配置 persona 生成回复并输入发送；按配置的聊天槽位循环扫描，识别最后发送者以跳过自己的消息，支持 dry-run 模式与日志记录，附坐标获取辅助脚本和 config.json 配置。适用于个人在桌面端管理多会话自动回复，依赖 Python 3.7+ 与 Groq API key，需手动标定屏幕坐标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PyAutoGUI 坐标点击循环扫描多个聊天槽位
- Groq API 按 persona 生成回复（默认 llama-3.1-8b-instant）
- dry-run 模式：只检测不点击、不发送
- 内置日志与坐标获取辅助脚本 01_get_cursor.py

## 适用场景

- Messenger/WhatsApp 多会话自动回复
- 上线前用 dry-run 验证回复判定逻辑
- 按自定义 persona 生成客服式回复

## 场景标签

`聊天机器人` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: This project automates chat replies (e.g., Messenger, WhatsApp) using screen automation with PyAutoGUI, clipboard ha
> L21: - Sends AI-generated replies based on your configured persona.
> L30: - A Groq API key (environment variable)

## 星数曲线

```mermaid
xychart-beta
    title "SagarBiswas-MultiHAT/ChatAutomationForMarketing-AI-Assistant 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-16", "2026-11-28", "2026-12-10"]
    y-axis "stars" 34 --> 38
    line [35, 36, 37, 37]
```

2026-11-11 35 → 2026-12-10 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `cb0277370caf` · [字段定义](../../DATASET.md)*
