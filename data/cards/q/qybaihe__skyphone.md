# qybaihe/skyphone

⭐ 1,085 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/qybaihe/skyphone) · [官网](https://skyphone.dev) · 个人维护 · 中文 README

**语音/文本控制 Android 手机，屏幕流接入 ChatGPT Skydive**

以单二进制 Rust CLI、桌面应用与 Android APK 三种形态提供：通过 scrcpy-server 在手机端硬件编码 H.264，经零转码 WebRTC 把屏幕流推给 ChatGPT Skydive 实时引擎，并支持语音或文本指令实时操作手机。另捆绑 SKILL.md 与 stdio MCP 服务器（screenshot/tap/swipe 等工具），可交给 Codex/Claude 等 agent 自主诊断与驱动设备。实时 Skydive 控制需要付费 ChatGPT 订阅；直接 MCP 设备工具无需订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零转码 WebRTC：Annex-B 直接打包 RTP，实测约 2% CPU、17-24 fps，带 H.265 回退
- 捆绑 MCP 服务器（协议 2024-11-05）与 SKILL.md，可注册到 Codex/Claude 等 agent
- Android 13+ 签名 APK 可脱离电脑独立运行，手机浏览器直接登录 ChatGPT
- 无硬编码分辨率：支持竖屏/横屏/折叠屏热切换与多设备并发

## 适用场景

- 用语音让 AI 帮我操作手机上的应用
- 把手机屏幕接给编码 agent，让它自主完成设备任务
- 无电脑情况下在 Android 手机上直接运行独立会话

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Set up on your computer in one sentence — control your Android phone by voice with ChatGPT Skydive**
> L24: > **Plan requirement:** Live Skydive control requires an **active paid ChatGPT subscription (Plus, Pro, or ProMax)*
> L177: Register the bundled `skyphone` skill and stdio MCP server once, then let your coding agent diagnose and drive you

## 星数曲线

```mermaid
xychart-beta
    title "qybaihe/skyphone 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 275 --> 1158
    line [348, 767, 969, 1085]
```

2026-12-21 348 → 2026-12-25 1,085（+737）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3ff53d37d5e4` · [字段定义](../../DATASET.md)*
