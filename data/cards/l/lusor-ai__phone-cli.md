# lusor-ai/phone-cli

⭐ 692 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/lusor-ai/phone-cli) · 组织维护

**让 AI agent 用 CLI/MCP 控制真实 iPhone 与 Android 手机的工具**

面向 coding agents 的单一命令行工具与 MCP 服务器（stdio 与回环 Streamable HTTP），控制真实 iPhone（iOS 27+）、Android 手机、模拟器及可选云手机。本地模式无需 Lusor 账号、模型 API key 与遥测。提供 28 个扁平 CLI 命令、16 个 MCP 工具、多 agent 设备租约并发控制、常驻 daemon、纯 Rust Direct ADB（USB/Wireless ADB TLS）、内嵌 usbmuxd、可选本地 ONNX OCR/UI 检测视觉读取，以及 macOS 桌面控制。提供 npm 预编译二进制；Linux arm64 需用 Rust 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 与 MCP 双接口（stdio 与回环 Streamable HTTP），含 16 个 MCP 工具
- iOS 27+ 无需 Xcode/WebDriverAgent/开发者签名，直接读 accessibility 树并做 HID 输入
- 设备租约（claim/lease）实现多 agent 并发共享设备
- 可选本地视觉读取：Apache-2.0/MIT ONNX OCR、UI 检测与 Set-of-Mark 覆盖图

## 适用场景

- 让 Claude Code/Cursor/Codex 等 agent 通过 MCP 操作真机进行测试
- 命令行批量截图、读取屏幕树、录制手机操作
- 在无 Xcode 环境下通过 USB/Wi-Fi 配对控制 iPhone

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: `phone-cli` gives coding agents a single command-line tool and MCP server (stdio and loopback Streamable HTTP) for 
> L53: - **Multi-agent concurrency with Streamable HTTP MCP and single-driver device leases.** `phone mcp --http [127.0.0.

## 星数曲线

```mermaid
xychart-beta
    title "lusor-ai/phone-cli 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 555
    line [19, 42, 161, 327, 507, 507]
```

2026-12-27 19 → 2027-01-02 507（+488）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2960b416167d` · [字段定义](../../DATASET.md)*
