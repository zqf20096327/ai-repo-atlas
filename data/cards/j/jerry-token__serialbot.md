# jerry-token/serialbot

⭐ 40 · Rust · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/jerry-token/serialbot) · [官网](http://serialbot.aiany.cc/) · 个人维护 · 中文 README

**内置 MCP 服务器的跨平台串口调试助手，供 AI agent 读写与验证开发板**

以 Rust 构建的轻量串口工具，覆盖多端口标签、TCP/UDP 连接、日志绘图、Modbus/SLCAN 解帧、XMODEM/YMODEM 文件传输与测试序列脚本。AI 侧通过内置 MCP 服务器让 Claude Code、Claude Desktop 等 agent 列举/打开端口、发送数据、等待回复；每次端口变更需用户批准，agent 发送的行在日志中标记 AI。MCP 服务器默认关闭、仅监听本机并需 token；应用本体在无 AI 时也是完整串口工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 MCP 服务器，agent 可打开端口、收发数据、等待期望回复
- agent 每次端口操作需用户批准，操作行标记 AI
- wait_for/query 等工具在本地过滤，减少进入模型上下文的字节数
- 应用、serialbot-cli 与 MCP 服务器共享同一核心

## 适用场景

- 让编码 agent 自行刷写固件并读取串口日志验证 ESP32/STM32 代码
- 调试 Modbus/SLCAN 设备并按自定义协议解码帧
- 在生产线上运行 send/expect 测试脚本做老化测试
- 作为无 AI 依赖的日常串口终端与日志绘图工具

## 场景标签

 · 领域:嵌入式开发/串口工具

## 证据(README 行号)

> L45: - 🧰 **A complete serial tool, even without AI**: live plots, test sequences and XMODEM / YMODEM transfers; decoding
> L81: - 🤖 A built-in MCP server lets Claude Code, Claude Desktop and other agents list and open ports, send data, wait fo
> L82: - ✅ Before an agent sends data, toggles a line or opens, closes or reconfigures a port, SerialBot asks you: **allow

## 星数曲线

```mermaid
xychart-beta
    title "jerry-token/serialbot 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1 --> 43
    line [4, 5, 7, 12, 14, 17, 18, 21, 25, 26, 29, 30, 32, 39, 40, 40]
```

2026-11-20 4 → 2026-12-19 40（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `99b1b18d957d` · [字段定义](../../DATASET.md)*
