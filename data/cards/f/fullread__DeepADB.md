# fullread/DeepADB

⭐ 27 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/fullread/DeepADB) · 个人维护

**给 AI Agent 提供通过 ADB 检查、控制与诊断 Android 设备的 MCP 服务器**

面向 AI Agent 的 MCP 服务器，通过 ADB 或在 Termux 中直接执行的方式对 Android 设备进行巡检、控制、测试与诊断，覆盖 UI 自动化、应用管理、日志、网络抓包、基带、固件、安全与硬件诊断。提供 49 个模块共 209 个工具、5 个资源与 4 个 prompt。支持双模式运行：默认 ADB 模式在 PC 主机上经 USB 与设备通信，检测到 Android 环境时自动切换为 Termux 内经 sh/su 直接执行的 LocalBridge 模式。README 包含 1.1.3 至 1.1.7 各版本在 Pixel 6a/Android 16 上的测试基线记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 209 个工具、5 个资源、4 个 prompt 覆盖 49 个模块
- ADB 主机桥接与 Termux 设备端直执行的双模式，启动时自动检测
- 支持 stdio、认证 HTTP，WebSocket/GraphQL 为可选传输
- 提供 llama.cpp 等本地模型的客户端配置文档

## 适用场景

- 让 AI Agent 通过自然语言对 Android 设备执行 UI 自动化与应用管理
- 用 AI 辅助诊断设备问题：读取 logcat、dumpsys、设备信息
- 在 Termux 内直接让本地模型通过 MCP 控制 Android 设备

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: MCP (Model Context Protocol) server for AI agents that need to inspect, control, test, and diagnose Android devices 
> L10: **209 tools, 5 resources, and 4 prompts across 49 modules**—from UI automation and application management to logs, 
> L68: DeepADB operates in two modes, auto-detected at startup:

## 星数曲线

```mermaid
xychart-beta
    title "fullread/DeepADB 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-17", "2026-12-26", "2026-12-31"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-12-02 24 → 2026-12-31 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `547024b1cfdf` · [字段定义](../../DATASET.md)*
