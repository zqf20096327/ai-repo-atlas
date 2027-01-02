# lusor-ai/blood-phone

⭐ 533 · Shell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lusor-ai/blood-phone) · [官网](https://github.com/lusor-ai/blood-phone) · 组织维护

**终端与 MCP 主机控制 Android/iPhone 手机的单二进制 CLI**

提供单个 1.53 MiB 的原生二进制，用于从终端或 stdio JSON-RPC 2.0 MCP 服务器（12 个工具）控制 Android 与 iPhone 设备：列出设备、读取 UI 快照（Markdown/JSON/compact 输出）、按 ref 或坐标执行 tap/long-tap/type/swipe/scroll/press、打开应用、截屏。Android 走本地 adb，iOS 27+ 通过零 Xcode 的 companion `phone` 辅助程序，另支持 vphone Unix domain socket 与 loopback WebDriverAgent。提供 curl 安装脚本、npx 运行与 Pi 扩展包；源码构建需 Blood 0.0.22 工具链（README 注明该语言为 pre-alpha）。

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

- 单二进制 1.53 MiB、零第三方依赖，中位冷启动 1.17 ms
- 内置 stdio JSON-RPC 2.0 MCP 服务器，暴露 12 个手机控制工具
- stale_ref 时在结构化内容中返回新鲜快照，支持同一轮重试
- 多通道接入：adb、零 Xcode iOS 27+ 辅助程序、vphone socket、loopback WDA

## 适用场景

- 让 Claude Code/Cursor 等 MCP 主机通过工具控制手机执行操作
- 在终端中自动化 Android/iOS 设备的 UI 测试或操作脚本
- 通过 vphone 虚拟机 socket 管理本地虚拟手机会话

## 场景标签

`GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L28: blood-phone: control iPhone and Android phones from your terminal
> L156: `blood-phone mcp` runs a pure-Blood stdio JSON-RPC 2.0 MCP server (`protocolVersion` `2025-03-26`). It reads newli
> L158: Add it to Claude Code, Cursor, Codex, or any stdio MCP host:

## 星数曲线

```mermaid
xychart-beta
    title "lusor-ai/blood-phone 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 417
    line [20, 34, 155, 262, 381, 381]
```

2026-12-27 20 → 2027-01-02 381（+361）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `63e62b675a5c` · [字段定义](../../DATASET.md)*
