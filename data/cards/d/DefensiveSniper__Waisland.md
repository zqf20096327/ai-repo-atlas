# DefensiveSniper/Waisland

⭐ 26 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/DefensiveSniper/Waisland) · 个人维护 · 中文 README

**驻留 Mac 刘海的个人 AI 代理，可后台操控应用与浏览器**

以 macOS 刘海为入口的个人 AI 代理：⌥Space 唤出，通过辅助功能树在后台驱动任意应用（支持唤醒 Electron/Chromium/Flutter 应用的隐藏 AX 树），不移动光标；内置自建 CEF Chromium 浏览器，经进程内 CDP 驱动。提供长期记忆、Markdown wiki、技能蒸馏、定时任务、Spaces 页面、iPhone/Watch 配对与端到端加密推送。Alpha 阶段，需源码构建，自备模型端点与 API key，UI 当前为中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 辅助功能树后台操控应用，唤醒 Electron/Chromium/Flutter 的隐藏 AX 树
- 自建 CEF Chromium 浏览器经进程内 CDP 由 agent 驱动
- 长期记忆按嵌入检索，wiki 接受 Claude Code 等其他 agent 经本地 MCP 提交
- iPhone/Apple Watch 配对，X25519+ChaCha20-Poly1305 端到端加密

## 适用场景

- 自然语言整理日程并自动建提醒
- 让 agent 定时抓取 AI 厂商动态生成中文摘要看板
- 后台代发邮件并在手机/手表上审批
- 用记忆图谱回顾自己的偏好与上下文

## 场景标签

`Agent 记忆` `浏览器自动化` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A personal AI agent that lives in your Mac’s notch.**
> L107: Waisland keeps personal memory, a project wiki and conversation history on your Mac. It can send clicks and keystr
> L139: |**Providers**|OpenAI Chat Completions, OpenAI Responses, and Anthropic Messages wire protocols — point `base_url`

## 星数曲线

```mermaid
xychart-beta
    title "DefensiveSniper/Waisland 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 27
    line [10, 17, 18, 19, 24, 25, 26, 26]
```

2026-12-14 10 → 2026-12-26 26（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `605aae649c8a` · [字段定义](../../DATASET.md)*
