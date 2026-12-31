# lusor-ai/blood-phone

⭐ 262 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lusor-ai/blood-phone) · [官网](https://github.com/lusor-ai/blood-phone) · 组织维护

**给终端与 MCP 主机提供 Android/iPhone 设备控制的单二进制 CLI**

以单个约 1.5 MiB 的原生二进制提供移动设备控制 CLI 与 stdio JSON-RPC 2.0 MCP 服务器（12 个工具），支持通过 adb 控制 Android（手机/平板/TV/Watch）、零 Xcode 的 iOS 27+ 配套 helper、vphone Unix socket 与 loopback WDA。命令输出 UI 树快照（seq/eN 引用）、Markdown 屏幕读取、点击/输入/滑动/按键/截图等操作，带 stale_ref 时的快照回传重试机制。面向需要在终端或 MCP 主机中驱动手机的开发者与 agent 使用者。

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

- 单文件 1.53 MiB 二进制，中位冷启动 1.17 ms，无外部语言包依赖
- 内置 stdio JSON-RPC 2.0 MCP 服务器，暴露 12 个设备控制工具
- 支持 adb、零 Xcode iOS 27+ helper、vphone socket、loopback WDA 多种通道
- UI 快照带 eN 引用与跨轮次会话持久化，stale_ref 返回新快照供重试

## 适用场景

- 在 Claude Code、Cursor 等 MCP 主机中让 agent 操作手机 UI
- 终端里对 Android/iOS 设备做截图、点击、输入等自动化操作
- 通过 USB/Wi-Fi/Tailscale 连接远程设备的自动化测试

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A single 1.53 MiB pure-Blood binary for controlling Android and iPhone devices from the terminal or MCP, with zero X
> L116: `blood-phone mcp` runs a pure-Blood stdio JSON-RPC 2.0 MCP server (`protocolVersion` `2025-03-26`). It reads newli
> L118: Add it to Claude Code, Cursor, Codex, or any stdio MCP host:

## 星数曲线

```mermaid
xychart-beta
    title "lusor-ai/blood-phone 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 286
    line [20, 34, 155, 262]
```

2026-12-27 20 → 2026-12-31 262（+242）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f36ef919ae50` · [字段定义](../../DATASET.md)*
