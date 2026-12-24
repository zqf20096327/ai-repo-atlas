# EmilLindfors/mcp

⭐ 18 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/EmilLindfors/mcp) · [官网](https://crates.io/crates/mcp_rs) · 个人维护

**面向微控制器的 Rust MCP 协议实现栈**

用 Rust 编写的 MCP（Model Context Protocol）实现栈，面向 `no_std`、无堆内存的嵌入式环境，目标硬件为 ESP32、RP2040 等微控制器及 Raspberry Pi 网关等小型主机。采用 sans-IO 设计，将协议协商与确认 UI 留在宿主端。由多个 crate 组成：设备侧工具描述与守卫（租约、幂等、限流）、stdio 宿主服务、串口二进制绑定、串口设备转 MCP 服务器网关、RGB 灯测试设备与 ESP32-C6 固件示例。包含模拟器与 SDK 兼容性测试工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- no_std、无堆、sans-IO 设计，面向微控制器
- 设备侧守卫机制：租约、幂等性、限流、确认
- 串口绑定采用 DCP v0.3 帧格式（COBS + CRC + CBOR），设备端无需 JSON 解析器
- 提供 RGB 灯模拟器与 rmcp SDK 兼容性测试工具

## 适用场景

- 为 ESP32 等 MCU 设备接入 MCP 协议
- 通过网关将串口连接的物理设备暴露为 MCP 服务器
- 验证工具调用后物理状态是否真正改变

## 场景标签

 · 领域:LLM 基础设施/嵌入式开发

## 证据(README 行号)

> L3: A minimal Rust MCP stack for devices: `no_std`, no heap, sans-IO. It's meant
> L31: |`mcp-device`|Physical-world semantics for MCP tools: static tool descriptors, strict validation, a device-side gua
> L33: |`mcp-host`|Serves any `Device` over MCP stdio. Dual-era: 2026-07-28 (stateless, `server/discover`, confirmation vi

## 星数曲线

```mermaid
xychart-beta
    title "EmilLindfors/mcp 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-21 18 → 2026-12-24 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8b0955f5deab` · [字段定义](../../DATASET.md)*
