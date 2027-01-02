# lusor-ai/phone-cli

⭐ 507 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lusor-ai/phone-cli) · 组织维护

**给 AI Agent 的手机控制 CLI 与 MCP 服务器**

phone-cli 是一个单二进制命令行工具与 MCP 服务器（stdio 与 loopback Streamable HTTP），让编码 Agent 通过终端控制真实 iPhone、Android 手机、模拟器及可选云手机。本地模式无需 Lusor 账号、模型 API key，也不上报遥测。提供 28 个 CLI 命令、16 个 MCP 工具、内置技能文件与多 Agent 设备租约机制；支持 USB/Wi-Fi/远程配对连接、常驻 daemon、本地 OCR/UI 检测混合视觉读取。预编译二进制覆盖 macOS/Linux/Windows，Linux arm64 需用 Rust 从源码构建。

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

- 提供 stdio 与 loopback Streamable HTTP 两种 MCP 服务模式，含 per-session 隔离与 bearer token 认证
- 纯 Rust Direct ADB 支持 USB bulk 与 Wireless ADB TLS 1.3 配对，无需外部 adb daemon
- 本地 ONNX OCR 与 UI 检测模型（Apache-2.0/MIT）实现 hybrid 屏幕读取与 Set-of-Mark 标注
- 多 Agent 并发通过设备租约（fencing token、过期回收）协调

## 适用场景

- 让 Claude Code/Cursor 等编码 Agent 通过 MCP 操作真实手机
- 多 Agent 并发自动化测试时用租约避免设备冲突
- 无 Xcode 环境下从命令行控制 iOS 27+ 真机

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: `phone-cli` gives coding agents a single command-line tool and MCP server (stdio and loopback Streamable HTTP) for 
> L47: `phone-cli` `v0.7.6` on github.com/lusor-ai/phone-cli ships all 28 flat CLI commands, `--format <compact|markdown|j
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7d44c76e23c5` · [字段定义](../../DATASET.md)*
