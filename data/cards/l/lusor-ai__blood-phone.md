# lusor-ai/blood-phone

⭐ 381 · Shell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lusor-ai/blood-phone) · [官网](https://github.com/lusor-ai/blood-phone) · 组织维护

**终端与 MCP 控制安卓/iPhone 设备的 CLI 工具**

单个 1.53 MiB 原生二进制，用 Blood 0.0.22 语言编译，无第三方依赖，从终端或 stdio JSON-RPC 2.0 MCP 服务器（12 个工具）控制 Android 与 iPhone 设备。命令覆盖设备列表、UI 树快照（单调 seq 与 e0..eN 引用）、Markdown 屏幕读取、tap/type/swipe/scroll/press、应用打开与 PNG 截图；Android 走 adb，iOS 27+ 走零 Xcode 配套 helper，另支持 vphone Unix socket 与回环 WDA。README 还提供与 Appium 的安装体积与冷启动对比数据，及 Pi 扩展包（11 个工具）。Blood 为 pre-alpha 编译器；浏览器 CDP、录制等功能在 Rust 版 phone-cli 中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 1.53 MiB 单二进制、零第三方包、1.17 ms 中位冷启动
- 内置 stdio JSON-RPC 2.0 MCP 服务器，12 个设备控制工具
- UI 快照采用跨轮次持久化的 { ref, seq } 引用，stale_ref 时返回新快照供一次性重试
- 多通道设备接入：adb、零 Xcode iOS 27+ helper、vphone socket、回环 WDA

## 适用场景

- 在终端里直接读取和操控连接的 Android/iPhone 屏幕与按键
- 把设备控制作为 MCP 工具接入 Claude Code、Cursor、Codex 等 host 供 agent 调用
- 为 Android TV、Fire TV、Wear OS 设备执行自动化测试脚本
- 通过 vphone 虚拟机 socket 管理本地虚拟设备会话

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: blood-phone: control iPhone and Android phones from your terminal
> L32: `blood-phone` has zero third-party Blood packages, zero `std.Unsafe`, zero C FFI, and zero Blood TLS or cryptograph
> L156: `blood-phone mcp` runs a pure-Blood stdio JSON-RPC 2.0 MCP server (`protocolVersion` `2025-03-26`). It reads newli

## 星数曲线

```mermaid
xychart-beta
    title "lusor-ai/blood-phone 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 417
    line [20, 34, 155, 262, 381]
```

2026-12-27 20 → 2027-01-01 381（+361）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6547b4d6b306` · [字段定义](../../DATASET.md)*
