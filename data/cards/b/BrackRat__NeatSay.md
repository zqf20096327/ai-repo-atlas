# BrackRat/NeatSay

⭐ 20 · Rust · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/BrackRat/NeatSay) · [官网](https://neatsay.app) · 个人维护 · 中文 README

**Windows AI 语音输入工具：说话打字、改写、派活给 Agent**

基于 Rust + Tauri 2 + React 构建的 Windows 原生语音输入工具。按住全局热键（默认右 Alt）说话即可转写并放到光标处；选中文本时同一热键改写/总结；非输入框场景把语音指令连同屏幕内容发给本地 ACP Agent（Claude Code、Codex、OpenCode 等）。支持 11 家 ASR/LLM 提供商及分离路由，API 密钥、历史与词典用 Windows DPAPI 本地加密，无中转服务器。要求 Windows 10/11 x64 与 WebView2，至少一家提供商的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一热键按场景自适应：听写、选区改写、Agent 派活
- 11 家提供商可选 ASR/LLM 分离路由与自定义样式
- 本地 ACP Agent 驱动，附截屏、指针轨迹与多轮追问
- DPAPI 本地加密存储、Ed25519 签名的后台更新

## 适用场景

- 在任意应用中用语音快速输入并自动润色文字
- 选中一段文本后口述要求就地改写或总结
- 离开键盘时用语音给本地编码 Agent 下达任务

## 场景标签

`语音识别` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20: NeatSay is a native Windows voice-input tool built with Rust, Tauri 2, and React. Press a single global hotkey, spe
> L44: |Agent Mode|Drive local ACP agents (Claude Code, Codex, OpenCode, Antigravity, plus experimental Pi / Oh My Pi / Mu
> L46: |Providers|11 providers with optional split ASR/LLM routing: Gemini, OpenAI, SiliconFlow, Bailian / DashScope, Deep

## 星数曲线

```mermaid
xychart-beta
    title "BrackRat/NeatSay 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 7 --> 21
    line [8, 16, 17, 20, 20]
```

2026-12-14 8 → 2026-12-19 20（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `2ea77dc5c640` · [字段定义](../../DATASET.md)*
