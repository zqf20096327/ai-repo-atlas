# ghorbelhamdi/buddy-android

⭐ 914 · Java · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ghorbelhamdi/buddy-android) · [官网](https://ghorbelhamdi.github.io/buddy-android/) · 个人维护 · 中文 README

**悬浮气泡中的 Android AI 助手：让代理代你操作手机**

Android 悬浮气泡应用，内嵌 Claude Code、Codex、OpenCode、Antigravity、Grok、Copilot、Pi 等代理，通过无障碍服务读取屏幕、点击、输入以代用户完成消息回复、购物、设置等任务；发送、发布、购买、删除前需用户确认。代理运行在应用内的 Alpine/proot 小型 Linux 中，经本地 MCP 服务器调用手机工具。无需 root、PC 或 adb；使用用户自有账号或套餐，也支持手机端 llama.cpp 本地模型与电脑端 Ollama/LM Studio 服务器。经 F-Droid、GitHub APK 与 Google Play（Buddy Code 测试版）分发。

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

- 多代理聊天与团队模式（leader+workers、pipeline、doer+checker）
- 后台模式与隐藏屏幕执行，配合无线调试免 PC 配置
- 手机端 llama.cpp 在 NPU/GPU/CPU 离线运行 Gemma/Qwen 模型
- 本地 MCP 服务器将手机工具暴露给外部代理会话

## 适用场景

- 让代理代我回复消息、操作购物车与手机设置
- 多代理同时在不同应用中比价并汇总结果
- 离线用手机本地模型完成简单任务
- 从手表或电脑浏览器查看和控制手机上的代理对话

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L18: **A floating chat bubble that lets Claude Code, Codex, OpenCode, Antigravity, Grok, Copilot or Pi use your Android 
> L20: Type or say what you want, like "reply to Sam that I'm running late" or "add a Switch 2 to my Amazon cart". Buddy r
> L74: Buddy is a normal Android app with an accessibility service, the kind of permission screen readers use. The agent r

## 星数曲线

```mermaid
xychart-beta
    title "ghorbelhamdi/buddy-android 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 326 --> 883
    line [372, 383, 386, 396, 409, 429, 439, 442, 447, 498, 520, 528, 548, 556, 564, 573, 585, 595, 607, 612, 683, 716, 752, 783, 800, 837, 837]
```

2026-12-04 372 → 2027-01-02 837（+465）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d9c4b1016e16` · [字段定义](../../DATASET.md)*
