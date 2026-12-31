# lusor-ai/phone-cli

⭐ 327 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lusor-ai/phone-cli) · 组织维护 · 中文 README

**让 AI agent 通过 CLI 与 MCP 控制真实 iPhone/Android 手机**

为 coding agent 提供单一命令行工具与 MCP 服务器（stdio 与 loopback Streamable HTTP），控制真实 iPhone（iOS 27+，无需 Xcode）、Android 手机、模拟器及可选云手机。含 25 条 CLI 命令、16 个 MCP 工具、设备 TTL 租约支持多 agent 并发、可选本地 ONNX OCR/UI 检测与 Set-of-Mark 覆盖层。本地模式无需账号、无模型 API key、无遥测；npm 提供 macOS/Linux 预编译二进制，Windows 与 Linux arm64 需 Rust 从源码构建。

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

- CLI 与 MCP（stdio/Streamable HTTP）双入口，16 个 MCP 工具
- 设备 TTL 租约（fencing token）支持多 agent 并发
- 可选本地 ONNX OCR/UI 检测模型与 Set-of-Mark 覆盖层
- Pure-Rust Direct ADB 支持 USB/Wi-Fi 无外部 adb daemon 连接

## 适用场景

- 让 Claude Code/Cursor 等 coding agent 操作真机做 UI 测试
- 无 Xcode 环境下从命令行自动化控制 iPhone
- 多 agent 场景下通过租约互斥共享设备
- 通过 computer-use 流程驱动 Android TV/Wear OS 等多形态设备

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: `phone-cli` gives coding agents a single command-line tool and MCP server (stdio and loopback Streamable HTTP) for 
> L49: - **Multi-agent concurrency with Streamable HTTP MCP and TTL device leases (`v0.7.0`).** `phone mcp --http [127.0.0

## 星数曲线

```mermaid
xychart-beta
    title "lusor-ai/phone-cli 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 357
    line [19, 42, 161, 327]
```

2026-12-27 19 → 2026-12-31 327（+308）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `343c68ac49de` · [字段定义](../../DATASET.md)*
