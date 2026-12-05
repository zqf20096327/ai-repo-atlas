# AuraFriday/terminal_mcp

⭐ 10 · Python · MPL-2.0 · 推送 2026-08-06 · [GitHub](https://github.com/AuraFriday/terminal_mcp) · [官网](https://aurafriday.com/) · 个人维护

**让 AI 连接任意设备与协议执行终端操作的 MCP 服务器**

一个 MCP 服务器，为 AI agent 提供统一终端接入能力：支持串口、SSH、Telnet、TCP、WebSocket、蓝牙（经典与 BLE）、RFC2217、Unix 套接字、命名管道、STDIO 等连接类型，附带 SFTP 文件传输、命令序列、原子执行、模式匹配、自动重连、会话日志与异步操作。面向需要让 AI 实际执行设备配置、固件烧录、服务器部署与工业监控的开发者与运维人员。以 Python 实现，声明跨 Windows/Linux/macOS 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一封装 10 类连接协议（串口/SSH/Telnet/蓝牙/BLE/Modbus 等）
- SSH 会话内直接 SFTP 传输文件，复用已有认证
- 会话级持久自动重连，设备复位断电不丢启动日志
- SSH 2FA/OTP 支持、密码不落盘、审计日志

## 适用场景

- 批量给现场 ESP32 设备并行烧录固件
- 通过 AI 对上百台交换机执行配置并保存
- 捕获嵌入式设备每次复位后的完整启动日志
- 反向分析未知 IoT 设备的通信协议

## 场景标签

 · 领域:开发运维/设备接入工具

## 证据(README 行号)

> L1: # Terminal_mcp — Your AI Can Finally Do Terminal Work
> L15: Your AI can connect to anything: servers, microcontrollers, network equipment, IoT devices, industrial systems. Ser
> L168: - **Terminal_mcp** - Connect to any device, any protocol

## 星数曲线

```mermaid
xychart-beta
    title "AuraFriday/terminal_mcp 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-05 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `27abbc435935` · [字段定义](../../DATASET.md)*
