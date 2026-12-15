# phone-harness/phone-harness

⭐ 7,326 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/phone-harness/phone-harness) · [官网](phone-harness.com) · 组织维护

**让编码 agent 操控真实手机的 CLI 工具**

phone-harness 提供 CLI 与 MCP 接口，使 Claude Code、Codex 等 agent 能滚动、点击、输入并读取真实手机屏幕。支持三条路径：iPhone 通过 macOS 的 iPhone Mirroring 窗口（Apple Vision OCR 读取、输入事件注入）、Android 通过 adb（截图与无障碍树）、以及托管的 Phone Harness Cloud 真机。统一 helpers API 屏蔽平台差异，内置 doctor 检查、Hermes/OpenClaw 插件集成与 iMessage 收发命令。限制包括 PIN 锁需人工解锁、无多点触控与相机流程、无图标识别。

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

- 统一 helpers API 跨 iPhone/Android/云真机（open_app/tap_text/screen 等）
- iPhone 经 iPhone Mirroring + Vision OCR，Android 经 adb + 无障碍树
- MCP 端点与 Hermes/OpenClaw 插件接入方式
- 云真机支持 iMessage 收发与浏览器实时画面

## 适用场景

- 让编码 agent 代为在手机上完成操作任务（如打车、下单）
- 在真实 iPhone/Android 上自动化测试自家应用
- 脚本化批量收发并读取 iMessage 消息

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Enable Claude Code, Codex, or any agent to use your real phone. The agent can
> L60: **MCP:** add `https://mcp.phone-harness.com/mcp` to any MCP client (setup). Cloud Android and iPhone only for now.
> L138: Every phone sits behind the same helpers, so a script written for one runs on the others.

## 星数曲线

```mermaid
xychart-beta
    title "phone-harness/phone-harness 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 4815 --> 7554
    line [5043, 5061, 5095, 5133, 5349, 5437, 5510, 5593, 5810, 5913, 6090, 6325, 6433, 6529, 6614, 6683, 6749, 6779, 6811, 6847, 7122, 7181, 7222, 7248, 7326]
```

2026-11-16 5,043 → 2026-12-15 7,326（+2,283）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `80fb61392d86` · [字段定义](../../DATASET.md)*
