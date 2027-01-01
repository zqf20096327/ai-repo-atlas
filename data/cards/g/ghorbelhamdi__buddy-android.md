# ghorbelhamdi/buddy-android

⭐ 837 · Java · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ghorbelhamdi/buddy-android) · [官网](https://ghorbelhamdi.github.io/buddy-android/) · 个人维护 · 中文 README

**悬浮气泡里的 Android AI 助手：让 coding agent 替你操作手机**

一个 Android 应用（Android 11+、64 位、免 root、无需 PC），以悬浮聊天气泡形式承载多个 coding agent（Claude Code、Codex、OpenCode、Antigravity CLI、Grok、Copilot、Pi 等）。agent 运行在应用内的 Alpine/proot Linux 中，通过本地 MCP 服务器调用手机工具（读屏、点按、输入、滚动、打开应用），发送/购买/删除等动作前请求用户批准。支持多 agent 组队协作、后台隐形屏幕、后台浏览器、例程、记忆、语音、Wear OS 手表，以及在手机 NPU/GPU/CPU 上离线运行 Gemma、Qwen 等本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 accessibility service + 本地 MCP（127.0.0.1）实现读屏/点按/输入的手机操作工具
- 在应用内 proot Linux 中运行 Claude Code、Codex、OpenCode、Grok 等多种 agent，使用用户自有账号计划
- 本地模型路径：llama.cpp 在手机 NPU/GPU/CPU 上离线运行 Gemma/Qwen，或经 Ollama/LM Studio/llama.cpp server 连接电脑
- 多 agent 组队（leader+workers、pipeline、doer+checker）与动作前批准机制

## 适用场景

- 用自然语言让 agent 代为回复消息、购物、设置手机
- 在 WhatsApp 等应用上按通知自动执行回复等任务
- 手机上离线用本地模型完成简单请求或长任务
- 把手机工具作为本地 MCP 服务器供电脑上的 agent 会话使用

## 场景标签

`多智能体` `GUI 自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L18: **A floating chat bubble that lets Claude Code, Codex, OpenCode, Antigravity, Grok, Copilot or Pi use your Android 
> L74: Buddy is a normal Android app with an accessibility service, the kind of permission screen readers use. The agent r
> L119: **On the phone itself:** Settings → Agents and models → Add a connection → **This phone**. Download Gemma 4 or Qwe

## 星数曲线

```mermaid
xychart-beta
    title "ghorbelhamdi/buddy-android 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 319 --> 884
    line [366, 372, 383, 386, 396, 409, 429, 439, 442, 447, 498, 520, 528, 548, 556, 564, 573, 585, 595, 607, 612, 683, 716, 752, 783, 800, 837]
```

2026-12-03 366 → 2027-01-01 837（+471）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7f2bc1cac13e` · [字段定义](../../DATASET.md)*
