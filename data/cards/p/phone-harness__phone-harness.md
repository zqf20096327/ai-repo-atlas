# phone-harness/phone-harness

⭐ 7,326 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/phone-harness/phone-harness) · [官网](phone-harness.com) · 组织维护

**让 coding agent 操控真实手机：滚动、点击、输入、读屏**

提供 CLI 与 MCP 服务，使 Claude Code、Codex 等编码 agent 能通过统一 helpers 操控真实手机：打开应用、点击坐标、输入文本、读取屏幕。iPhone 走 macOS iPhone Mirroring（Vision OCR），Android 走 adb（截图+无障碍树），另有 Phone Harness Cloud 托管云 Android/iPhone。手机端无需安装任何内容，无需越狱。OCR 有限制：仅识别文本，无多点触控、摄像头/Face ID 流程。安装依赖 uv 与 Python 3.12，由 agent 引导完成配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 helpers 抽象 iPhone/Android/云手机，脚本跨平台复用
- MCP 服务端点可接入任意 MCP 客户端
- 支持 Claude Code、Codex、Grok Bot 等编码 agent 的引导式安装流程
- 提供 Hermes Agent 与 OpenClaw 插件集成

## 适用场景

- 让 agent 代为操作手机完成下单等真实任务
- 在云端手机上做 App 自动化测试
- 无本地手机时用托管 iPhone/Android 供 agent 使用

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Enable Claude Code, Codex, or any agent to use your real phone. The agent can
> L60: **MCP:** add `https://mcp.phone-harness.com/mcp` to any MCP client (setup). Cloud Android and iPhone only for now.
> L111: - **iPhone:** captures the iPhone Mirroring window, reads it with Apple's Vision OCR, and sends taps, swipes and t

## 星数曲线

```mermaid
xychart-beta
    title "phone-harness/phone-harness 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 4794 --> 7471
    line [5017, 5043, 5061, 5095, 5133, 5349, 5437, 5510, 5593, 5810, 5913, 6090, 6325, 6433, 6529, 6614, 6683, 6749, 6779, 6811, 6847, 7122, 7181, 7222, 7248]
```

2026-11-15 5,017 → 2026-12-14 7,248（+2,231）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `9e7c46bc025e` · [字段定义](../../DATASET.md)*
