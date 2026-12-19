# nishankk18/glide

⭐ 3 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nishankk18/glide) · 个人维护

**macOS 语音+屏幕 AI 代理：说话即操作电脑，支持任意模型**

面向 macOS 用户的开源语音与屏幕代理：用户说出指令，应用持续读取屏幕流，交由所选模型规划并执行操作。提供四种执行模式（Dry-run 预演、Background 后台、Drive 实际键鼠、Guide 指示不操作），带安全门控（发送/删除/付款前询问、双击 Esc 全停、密码字段不读取）。模型通过 `vendor:model` 字符串选择，各适配器为纯 HTTP 客户端，无厂商 SDK。安装方式为 DMG 下载或源码构建（需 Xcode Command Line Tools 与 Python 3.11+）。MIT 许可，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种执行模式：Dry-run 预演、Background 后台不动指针、Drive 实键鼠、Guide 只指示不操作
- 语音输入可用本地 Whisper/Parakeet/Canary 模型留在本机
- 持续屏幕流 + 命令逐行执行，即时命令绕过模型约毫秒级运行
- MCP server 支持 Claude Code、Codex、Cursor 观察屏幕并执行任务

## 适用场景

- 用语音或文字让代理代为操作 macOS 应用完成任务
- 在浏览器中按元素名称填写表单、点击链接
- 通过本地模型在无 API key 环境下运行屏幕代理

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **The open-source OpenAI Skydive alternative: a voice and screen AI agent for macOS that works with any model.** Say
> L47: |One vendor's models only|One `vendor:model` string picks the planner: OpenAI, Anthropic, Gemini, OpenRouter, DeepS
> L173: - **Native macOS app.** A menu-bar app with push to talk (hold the talk shortcut, ⌃Space by default), an on-screen

## 星数曲线

```mermaid
xychart-beta
    title "nishankk18/glide 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `b4fb5c28efa6` · [字段定义](../../DATASET.md)*
