# isonlycoolie/starfall

⭐ 13 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/isonlycoolie/starfall) · [官网](https://theskyfall.site) · 个人维护

**开源自研桌面 AI 代理：用语音/文字让 AI 操作 Windows/Mac 应用**

基于 Rust 构建的桌面自动化代理，用户以语音或文字下达指令，AI 通过系统无障碍接口读取窗口控件名称与状态并以真实鼠标键盘执行操作，无需与目标应用做集成。支持多种 AI 接入方式：已有 Claude/ChatGPT 订阅（经 Claude Code/Codex）、API key、或本地模型。语音在本机识别，简单指令不调用 AI 直接执行；支付、发送、删除等操作需用户确认。Windows 提供安装包，Mac 支持 Apple silicon（macOS 13+），也可从源码构建。语音与免 AI 简单指令目前仅支持英语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以文本方式向 AI 提供控件名称与状态，仅在必要时请求截图
- 语音本机识别，无服务器、无账号、不收集使用数据
- 支持 Claude Code/Codex 订阅、API key 或 Ollama/LM Studio 本地模型接入
- 支付/发送/删除需逐次确认，结果未发生不报告完成

## 适用场景

- 语音指挥电脑完成邮件回复、应用操作等日常任务
- 利用已有的 Claude/ChatGPT 订阅驱动桌面自动化
- 在本地模型下离线操作应用、数据不出机

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The open source alternative to OpenAI’s Skydive.
> L23: Tell starfall what you want done. It opens the right app, works in it with your real pointer and keyboard, and tell
> L27: **Your choice of AI.** Use your Claude plan through Claude Code, your ChatGPT plan through Codex, an API key, or a 

## 星数曲线

```mermaid
xychart-beta
    title "isonlycoolie/starfall 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 14
    line [4, 5, 6, 7, 12, 13, 13]
```

2026-12-19 4 → 2027-01-02 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c7f67858d044` · [字段定义](../../DATASET.md)*
