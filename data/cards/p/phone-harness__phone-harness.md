# phone-harness/phone-harness

⭐ 7,732 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/phone-harness/phone-harness) · [官网](phone-harness.com) · 组织维护

**让编码 agent 操控真实手机（点击/输入/读屏）的工具**

phone-harness 通过统一的 Python helpers 让 Claude Code、Codex 等 coding agent 在真实手机上执行滚动、点按、输入与读屏操作，手机端无需越狱或安装任何组件。支持四类后端：Mac 上经 iPhone Mirroring + Apple Vision OCR 驱动 iPhone，Windows/Linux 用实验性的 BetterMirroring，Android 经 adb（截图+辅助功能树），以及托管的 Phone Harness Cloud 手机。CLI 用 uv 安装，另提供 MCP 端点与 Hermes/OpenClaw 插件。限制包括：OCR 只识别文本不识别图标、无多点触控/摄像头/Face ID 流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 helpers 抽象：同一脚本可驱动 iPhone、Android 与云端手机
- 四种后端：Mac iPhone Mirroring、Windows/Linux BetterMirroring、adb Android、Cloud 手机
- 提供 MCP 端点及 Hermes Agent、OpenClaw 插件集成
- 云端 iPhone 支持 iMessage 收发，watch 以 JSON Lines 逐行输出新消息

## 适用场景

- 让 agent 在真实手机上代为完成 App 操作任务（如叫车、点外卖）
- 在云 Android/iPhone 上做 App 自动化测试
- 用脚本监听并程序化处理 iCloud 手机的 iMessage 收发

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Enable Claude Code, Codex, or any agent to use your real phone. The agent can
> L76: **MCP:** add `https://mcp.phone-harness.com/mcp` to any MCP client (setup). Cloud Android and iPhone only for now.
> L154: Every phone sits behind the same helpers, so a script written for one runs on the others.

## 星数曲线

```mermaid
xychart-beta
    title "phone-harness/phone-harness 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5380 --> 7945
    line [5593, 5810, 5913, 6090, 6325, 6433, 6529, 6614, 6683, 6749, 6779, 6811, 6847, 7122, 7181, 7222, 7248, 7326, 7436, 7469, 7534, 7577, 7616, 7638, 7680, 7708, 7732]
```

2026-11-25 5,593 → 2026-12-24 7,732（+2,139）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9b3fdb80400d` · [字段定义](../../DATASET.md)*
