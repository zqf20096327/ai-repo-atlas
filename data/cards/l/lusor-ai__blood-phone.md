# lusor-ai/blood-phone

⭐ 34 · Shell · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lusor-ai/blood-phone) · [官网](https://github.com/lusor-ai/blood-phone) · 组织维护

**给终端与 AI agent 用的手机控制 CLI 和 MCP 服务器**

以单个 Blood 语言编译的二进制（1.45 MiB，零第三方依赖）提供终端控制 Android 与回环 iPhone 的能力：通过固定参数调用 adb 控制 Android，通过回环 HTTP 与 WebDriverAgent 通信控制 iPhone，提供设备列表、UI 快照、点击、输入、滑动、截图等 CLI 命令，并内置 stdio JSON-RPC 2.0 MCP 服务器（11 个工具）供 Claude Code、Cursor、Codex 等 MCP 宿主调用。快照采用带 eN 引用的代际机制，stale_ref 时返回新屏幕内容以便单轮内重试。iOS 27+ 原生零 Xcode 控制需使用同系列的 phone-cli（Rust）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单个 1.45 MiB 二进制，零第三方依赖、零 C FFI，冷启动中位数 1.17 ms
- 内置 stdio JSON-RPC 2.0 MCP 服务器，暴露 11 个手机控制工具
- 带 eN 引用的 Markdown UI 快照与跨轮会话快照持久化，stale_ref 时附新快照供单轮重试
- iPhone 仅允许回环地址 HTTP，拒绝 https 与非回环主机

## 适用场景

- 让 AI agent 通过 MCP 在真实手机上执行点击、输入、截图等操作
- 在终端用命令行自动化 Android 模拟器或 USB/Wi-Fi 连接的设备
- 以结构化 Markdown/JSON 读取手机屏幕 UI 树做测试脚本

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L109: |`mcp`|Run the newline-delimited stdio JSON-RPC 2.0 MCP server.|
> L116: Add it to Claude Code, Cursor, Codex, or any stdio MCP host:

## 星数曲线

```mermaid
xychart-beta
    title "lusor-ai/blood-phone 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 19 --> 35
    line [20, 34]
```

2026-12-27 20 → 2026-12-28 34（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2fcf45ddd17f` · [字段定义](../../DATASET.md)*
