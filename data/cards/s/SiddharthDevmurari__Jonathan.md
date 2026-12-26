# SiddharthDevmurari/Jonathan

⭐ 3 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/SiddharthDevmurari/Jonathan) · [官网](https://youtu.be/2OsUJ-_bO98) · 个人维护

**Windows 语音/文字驱动的桌面自动化 agent，支持印地语**

开源的 Windows 桌面 agent：用户用英语、印地语或 Hinglish 说出或输入指令，Jonathan 在屏幕上执行打开应用、点击、输入、搜索、发送等操作。默认使用免费 Gemini key，可在测试后切换 Claude、OpenAI、OpenRouter 或经 Ollama 的本地规划器。内置安全机制：发送、付费、删除等不可撤销操作前必须确认，语音无法批准金钱/删除类操作。提供安装包与便携版，无需管理员权限；安装包尚未代码签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持英语、印地语和 Hinglish 的指令、语音与回复
- 不可撤销操作前弹出确认卡片，语音无法批准付款/删除
- 自有指针执行点击，不占用用户鼠标；托盘常驻与全局快捷键
- 常用命令（音量、深色模式等）约 1 ms 响应、不调用 AI

## 适用场景

- 用 Hinglish 语音指挥电脑完成发 WhatsApp 消息、写邮件草稿
- 通过 Google Calendar/Drive API 精确管理日程与文件上传
- 用自然语言查找本地文件、打开应用、控制 Windows 设置

## 场景标签

`GUI 自动化` `AI 助手` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L20: **Jonathan** is a free, open-source desktop agent for Windows. You say what you want (or type it), and Jonathan
> L22: Hinglish**, it runs on a **free Gemini key**, and it **always asks before anything you can't take back**.
> L49: |AI models|Gemini (default), Claude, OpenAI, OpenRouter after a test; local planner via Ollama|OpenAI only|Many pro

## 星数曲线

```mermaid
xychart-beta
    title "SiddharthDevmurari/Jonathan 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `9e2045589076` · [字段定义](../../DATASET.md)*
