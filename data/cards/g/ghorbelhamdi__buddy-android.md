# ghorbelhamdi/buddy-android

⭐ 409 · Java · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/ghorbelhamdi/buddy-android) · [官网](https://ghorbelhamdi.github.io/buddy-android/) · 个人维护

**悬浮气泡中的 Android AI 助手：让 agent 代你操作手机**

一款 Android 应用，在悬浮聊天气泡中运行 Claude Code、Codex、OpenCode、Antigravity、Grok、Copilot 或 Pi 等 agent，通过无障碍服务读取屏幕、点击与输入，代用户完成发消息、购物、设置等任务。agent 在应用内的 Alpine proot Linux 中运行，经本地 MCP 服务器调用手机工具；发送/支付/删除前强制用户审批。使用用户自己的账号套餐，无需 PC、adb、root 或 API key；支持多 agent 团队协作、后台模式、通知触发、本地模型（llama.cpp 跑在 NPU/GPU/CPU）与 Ollama/LM Studio 服务器。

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

- 无障碍服务 + 本地 MCP 服务器实现读屏、点击、输入的手机操作
- 多 agent 团队协作（leader+workers、pipeline、doer+checker 三种形态）
- 本地模型：llama.cpp 在手机 NPU/GPU/CPU 离线运行 Gemma/Qwen
- 发送、支付、删除等操作由应用强制弹出审批卡片

## 适用场景

- 用一句话让 agent 代发消息、加购物车、操作智能家居
- 按规则自动回复 WhatsApp 客户咨询
- 在手机上让 agent 构建并安装 APK 应用
- 通过 Ollama/本地模型离线使用，数据不出设备

## 场景标签

`AI 助手` `GUI 自动化` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: **A floating chat bubble that lets Claude Code, Codex, OpenCode, Antigravity, Grok, Copilot or Pi use your Android 
> L67: Buddy is a normal Android app with an accessibility service, the kind of permission screen readers use. The agent r
> L80: **On the phone itself:** Settings → Agents and models → Add a connection → **This phone**. Download Gemma 4 or Qwen

## 星数曲线

```mermaid
xychart-beta
    title "ghorbelhamdi/buddy-android 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 179 --> 415
    line [198, 209, 216, 218, 223, 232, 249, 269, 288, 294, 303, 308, 313, 318, 325, 333, 340, 344, 349, 356, 360, 366, 372, 383, 386, 396, 396]
```

2026-11-08 198 → 2026-12-08 396（+198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5ca90424963a` · [字段定义](../../DATASET.md)*
