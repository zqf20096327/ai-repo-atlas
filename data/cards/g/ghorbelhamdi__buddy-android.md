# ghorbelhamdi/buddy-android

⭐ 564 · Java · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/ghorbelhamdi/buddy-android) · [官网](https://ghorbelhamdi.github.io/buddy-android/) · 个人维护

**悬浮气泡 AI 助手：让编程 Agent 替你操作 Android 手机**

Android 悬浮聊天气泡应用，接入 Claude Code、Codex、OpenCode、Antigravity、Grok、Copilot、Pi 等 Agent，读取屏幕、点击、输入以代用户完成消息回复、购物、智能家居等任务。机制：应用内嵌 Alpine Linux（proot）运行 Agent，通过本机 MCP 服务器调用无障碍服务工具；发送/支付/删除前强制审批。需 64 位 Android 11+，无需 root/adb/PC；支持本机 llama.cpp（NPU/GPU）或电脑端 Ollama/LM Studio 离线模型。早期阶段（2.6），未上架 Google Play。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Agent 在应用内 Linux 中运行，经本地 MCP 调用读屏/点击/输入工具
- 多 Agent 协作团队（leader+workers、pipeline 等结构），各自可接不同模型
- 本机离线模型：llama.cpp 跑 Gemma/Qwen（NPU/GPU/CPU），或电脑端 Ollama/LM Studio/llama.cpp 服务器
- 后台浏览器与例程（Routines）重放任务步骤

## 适用场景

- 让 Agent 代我回消息、加购物车、操作智能家居
- 无电脑/root 情况下在手机上离线跑本地模型执行任务
- 多个 Agent 分工在同一聊天里并行比较不同购物网站
- 把手机工具作为 MCP 服务器供我自己的 Claude Code/Codex 会话使用

## 场景标签

`多智能体` `GUI 自动化` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L16: **A floating chat bubble that lets Claude Code, Codex, OpenCode, Antigravity, Grok, Copilot or Pi use your Android 
> L70: Buddy is a normal Android app with an accessibility service, the kind of permission screen readers use. The agent r

## 星数曲线

```mermaid
xychart-beta
    title "ghorbelhamdi/buddy-android 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 283 --> 589
    line [308, 313, 318, 325, 333, 340, 344, 349, 356, 360, 366, 372, 383, 386, 396, 409, 429, 439, 442, 447, 498, 520, 528, 548, 556, 564]
```

2026-11-21 308 → 2026-12-20 564（+256）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4c06e3456094` · [字段定义](../../DATASET.md)*
