# lusor-ai/blood-phone

⭐ 155 · Shell · MIT · 推送 2026-12-29 · [GitHub](https://github.com/lusor-ai/blood-phone) · [官网](https://github.com/lusor-ai/blood-phone) · 组织维护

**给 AI agent 提供手机控制的 CLI 与 stdio MCP 服务器**

单一原生二进制（1.45 MiB，零第三方依赖）工具：Android 经本地 adb、iPhone 经回环 WebDriverAgent HTTP 提供设备枚举、UI 快照（Markdown 输出、eN 引用）、点击/输入/滑动/截图等控制命令；内置 11 个工具的 stdio JSON-RPC 2.0 MCP 服务器，供 Claude Code、Codex、Cursor 等宿主一键接入，供 agent 读取屏幕并操作手机。预编译二进制覆盖 macOS arm64 与 Linux x86_64，其余架构需 Blood 0.0.22（pre-alpha）工具链从源码构建。无 TLS/云模式。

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

- 单一 1.45 MiB 原生二进制，零第三方依赖，1.17 ms 冷启动
- 内置 11 工具的 stdio JSON-RPC 2.0 MCP 服务器
- Markdown 屏幕输出带 eN 引用，stale_ref 时随错误返回新鲜快照供单轮重试
- Android adb（Wi-Fi/USB/模拟器）与 iPhone 回环 WDA 双通道

## 适用场景

- 让 Claude Code/Codex/Cursor 等 agent 通过 MCP 控制真机或模拟器
- 终端下快速查看与操作 Android/iPhone 设备 UI
- 为 agent 自动化提供可复现的屏幕快照与引用定位

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: blood-phone: control iPhone and Android phones from your terminal
> L32: `blood-phone` has zero third-party dependencies, zero `std.Unsafe`, zero C FFI, and zero Blood TLS or cryptography.
> L153: `blood-phone mcp` runs a pure-Blood stdio JSON-RPC 2.0 MCP server (`protocolVersion` `2025-03-26`). It reads newli

## 星数曲线

```mermaid
xychart-beta
    title "lusor-ai/blood-phone 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 7 --> 168
    line [20, 34, 155]
```

2026-12-27 20 → 2026-12-30 155（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7047b465a970` · [字段定义](../../DATASET.md)*
