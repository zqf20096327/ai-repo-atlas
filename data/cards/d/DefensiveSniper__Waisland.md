# DefensiveSniper/Waisland

⭐ 24 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/DefensiveSniper/Waisland) · 个人维护 · 中文 README

**驻留 Mac 刘海区的 Spotlight 式 AI agent，代你操作应用与浏览器**

面向 macOS 终端用户的桌面 AI agent：按 ⌥Space 从刘海弹出，通过无障碍树后台驱动原生应用（可唤醒 Electron/Chromium/Flutter 的隐藏 AX 树），无可用树时回退到 YOLO+Vision OCR 的视觉定位；浏览器侧内置自编译 CEF Chromium，经进程内 CDP 驱动。提供嵌入检索的长期记忆、Markdown wiki（本地 MCP 端点供 Claude Code 等外部 agent 提交）、技能蒸馏、定时任务、iPhone/Watch 配对端到端加密推送。UI 目前为中文。需 macOS 14+、Swift 6.1 与 Rust 工具链从源码构建，模型端点需自行配置 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经无障碍树后台操作应用，不动光标、不抢前台，AX 不可用时回退视觉定位
- 内置自编译 CEF Chromium，经进程内 CDP 驱动，无需扩展与调试端口
- 长期记忆嵌入检索、wiki 多 agent 协作（git 分支校验合并）、技能蒸馏
- iPhone/Apple Watch 配对，X25519+ChaCha20-Poly1305 端到端加密

## 适用场景

- 在不切换窗口的前提下让 agent 替我操作聊天、编辑器等原生应用
- 让 agent 在内置浏览器里读页面、填表单、填登录凭据
- 把项目知识沉淀到 wiki，并让 Claude Code 等 agent 检索与提交页面
- 通过 iPhone/Watch 远程审批任务与查看会话

## 场景标签

`AI 助手` `GUI 自动化` `浏览器自动化` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A Spotlight-style AI agent in your Mac's notch that uses your apps and your browser for you.**
> L85: |**Providers**|OpenAI Chat Completions, OpenAI Responses, and Anthropic Messages wire protocols — point `base_url` 
> L106: |**Wiki**|A Markdown wiki for projects, topics and sources — the things you work on, kept apart from the facts abo

## 星数曲线

```mermaid
xychart-beta
    title "DefensiveSniper/Waisland 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 9 --> 25
    line [10, 17, 18, 19, 24]
```

2026-12-14 10 → 2026-12-21 24（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `07b312111207` · [字段定义](../../DATASET.md)*
