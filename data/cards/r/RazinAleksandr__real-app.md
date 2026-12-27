# RazinAleksandr/real-app

⭐ 44 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/RazinAleksandr/real-app) · [官网](https://real-agents.dev/) · 个人维护

**为多会话运行 Claude Code/Codex 代理的跨设备桌面协调端**

Real 是面向 Mac 与 Windows 的开源应用，供同时运行多个 Claude Code 与 Codex 会话的开发者使用。它将所有会话集中在一个窗口：Map 视图按 Space/项目/会话展示谁在工作、谁等待回复；聊天保持原生会话，终端与 VS Code 可打开同一会话；iPhone 端经端到端加密访问同一会话。Space 支持独立账号（含 Anthropic 兼容 API 接入 DeepSeek、Kimi、GLM、Qwen 等）；AJournal 提供代理可读的按项目笔记，Proactive 层默认关闭、经用户确认后才发送。限制：Claude Code 与 Codex 为已验证代理，Mac 源码构建需未开源的 ctx。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Map/Wall 视图集中管理多个代理会话，最多 12 个聊天并排
- 同一会话跨 Mac 终端、VS Code、iPhone 浏览器访问，端到端加密中继
- Space 支持独立账号与 Anthropic 兼容 API（DeepSeek/Kimi/GLM/Qwen）
- AJournal 项目笔记与语音转写；Proactive 默认关闭需用户确认

## 适用场景

- 同时运行多个 Claude Code/Codex 会话并跟踪各自状态
- 在手机上回复代理提出的问题
- 为不同客户/项目隔离独立的代理账号与工作目录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Real** is a free, open-source app for Mac and Windows, for people who run many Claude Code and Codex sessions at
> L59: also run on another provider with an Anthropic-compatible API, such as DeepSeek, Kimi, GLM or Qwen: add it with its

## 星数曲线

```mermaid
xychart-beta
    title "RazinAleksandr/real-app 星数(近 14 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 48
    line [3, 5, 6, 12, 15, 19, 21, 22, 31, 40, 42, 43, 44, 44]
```

2026-12-09 3 → 2026-12-27 44（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e5e0eae5e49d` · [字段定义](../../DATASET.md)*
