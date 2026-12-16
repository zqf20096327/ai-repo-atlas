# KenKaiii/Roamies

⭐ 639 · JavaScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/KenKaiii/Roamies) · [官网](https://www.kenkais.com) · 个人维护

**桌宠形态的 AI 助手：对话、记忆待办、屏幕指路与代操作**

Roamies 是驻留屏幕的桌面 AI 伙伴应用，支持语音/快捷键文字输入、语音回复、记忆与提醒、屏幕标注指路（圈出按钮并逐步引导）、代替点击与输入、定时后台任务、技能安装与 MCP 连接管理。模型侧可用 Claude/ChatGPT 订阅登录或 Gemini/Grok/Kimi 等 API key，也支持 Ollama、LM Studio 等本地模型。提供 macOS/Windows 安装包与 Linux (beta) 包；语音在 Windows/Linux 依赖 Parakeet TDT 模型（约 670 MB，安装时下载）；开发构建需 Rust、Node.js 24+ 与 Tauri。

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

- 屏幕标注指路：圈出真实按钮并逐步语音引导（GUI grounding）
- 记忆与精确提醒、定时后台 agent 任务（Routines）
- 本地模型支持：Ollama/LM Studio/任意 OpenAI 兼容服务器
- 技能安装与官方 MCP server 连接管理，风险操作默认关闭

## 适用场景

- 口头交代待办，让它到点提醒
- 让 AI 圈出屏幕上的按钮，一步步教我操作陌生软件
- 阅读网页时在旁边画出图解/时间线/3D 模型解释内容
- 用本地 Qwen3-VL 模型离线跑一个桌面助手

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Roamies is a little AI buddy that lives on your desktop. It stays by your cursor, talks back in its own
> L31: - **It draws on your screen.** Rings the exact button to click, walks you through each step, and sketches answers b

## 星数曲线

```mermaid
xychart-beta
    title "KenKaiii/Roamies 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 278 --> 666
    line [310, 328, 349, 372, 389, 410, 430, 453, 469, 480, 485, 492, 504, 513, 527, 539, 554, 558, 567, 573, 579, 586, 588, 604, 620, 634]
```

2026-11-17 310 → 2026-12-16 634（+324）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `973fb804b991` · [字段定义](../../DATASET.md)*
