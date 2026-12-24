# abdul-haadi/glidewise

⭐ 4 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/abdul-haadi/glidewise) · [官网](https://abdul-haadi.github.io/glidewise/) · 个人维护

**Windows 开源语音+屏幕 AI 电脑操作代理（OpenAI Skydive 替代）**

面向 Windows 10/11 的语音与屏幕代理：按住快捷键说出任务，软件观察屏幕并用鼠标键盘执行（如打开记事本写清单、回复 Outlook 邮件）。支持 OpenAI、Anthropic、Gemini、OpenRouter 或本地模型，密钥存于 Windows Credential Manager。提供 Background/Drive/Dry run 三种模式，发送、删除、支付等操作前强制弹出 Allow/Deny 确认。通过 Releases 页 MSI 安装包安装，也可从源码构建（需 Rust、Python 3.11+、.NET SDK）。项目为 Freefall 的 fork，状态为早期，安装器未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音输入任务，AI 观察屏幕并操作鼠标键盘执行
- 支持任意模型：OpenAI/Anthropic/Gemini/OpenRouter/本地模型
- 发送/删除/支付前强制 Allow/Deny 确认（代码级强制）
- Background 模式不动用户鼠标；数据仅发送至所选模型提供商，无遥测

## 适用场景

- 用语音让 PC 代为操作应用（开软件、写邮件）
- 在 Windows 上使用本地模型实现数据不出机的电脑代理
- 需要确认门槛的桌面自动化操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: Glidewise is a voice and screen agent for Windows. Hold a shortcut, say what you want ("open Notepad and write a sho
> L15: OpenAI Skydive lets ChatGPT operate your computer by voice, but it runs only in the ChatGPT app for **Mac**. As of 

## 星数曲线

```mermaid
xychart-beta
    title "abdul-haadi/glidewise 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d5ee534ce5fe` · [字段定义](../../DATASET.md)*
