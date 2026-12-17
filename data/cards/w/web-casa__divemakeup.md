# web-casa/divemakeup

⭐ 170 · Go · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/web-casa/divemakeup) · 个人维护 · 中文 README

**开源跨平台实时桌面视觉教学与可控 AI Computer Use 伴侣**

以 100% Go 与 MyGo Native GPU 编写的桌面 AI 伴侣：默认以只读模式提供屏幕标注与语音引导的实时视觉教学，用户显式确认后才解锁 OS 写入控制。采用多进程隔离架构（launcher/只读 UI/SafetyBroker/独立审批窗口/watchdog），双击 Esc 或触碰鼠标键即撤销写租约。支持三层 BYOK 模型配置（Realtime/L1 Decision/L3 Planner）、OS Keychain 隔离、8 种系统语言跟随，并通过官方 Go MCP SDK 向 Claude Desktop、Cursor、Codex 暴露桌面工具。提供 macOS/Windows/Linux 预编译安装包与离线沙箱、Replay 时间线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认只读教学模式，写操作需 UI 内双重确认，多进程 HMAC 隔离与毫秒级人工接管
- 三层 BYOK 模型（Qwen Omni/Gemini Live/OpenAI Realtime、Gemini/Cloudflare/DeepSeek/Claude/Ollama）
- 零 Electron 零 WebView 的约 30MB 原生 GPU UI 与透明点击穿透标注
- 官方 Go MCP SDK stdio 服务器向外部编码 agent 暴露桌面工具；内置零网络离线沙箱与 Replay

## 适用场景

- 需要跨平台实时屏幕标注与语音引导的桌面教学伴侣
- 在默认只读、可审计的前提下让 AI 受控操作电脑
- 让 Claude Desktop/Cursor/Codex 通过 MCP 调用安全桌面工具
- 无网络环境下用离线沙箱练习视觉标注

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source, cross-platform Skydive alternative — a 100% Go + MyGo Native GPU real-time visual desktop tutor &amp; 
> L47:  Four-step safe visual tutoring and takeover workflow: Observe Privately, Guide Visually, Approve Writes, Takeover 


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `403265f041e3` · [字段定义](../../DATASET.md)*
