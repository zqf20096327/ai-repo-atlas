# EmilLindfors/mcp

⭐ 18 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/EmilLindfors/mcp) · [官网](https://crates.io/crates/mcp_rs) · 个人维护

**给 Rust/嵌入式设备编写 MCP 协议程序的最小 crate 集**

一组 Rust crate，用于在微控制器和计算机上实现 MCP（Model Context Protocol）服务端与设备工具：核心库支持 no_std、无堆、sans-IO，设备可通过 WiFi 或串口直连提供 MCP 服务。包含设备语义层（工具描述符、租约、幂等、确认门控）、串口绑定、网关、事件唤醒 agent，以及 RGB 灯、pH 计、摄像头、热泵等示例设备与 ESP32-C6/RP2350 固件。协议版本支持 2026-07-28 与旧客户端 initialize。固件尚未在真实硬件上运行验证。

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

- no_std、无堆、sans-IO 的 MCP 服务端，微控制器可直接提供服务
- 设备扩展提供状态资源、验证（pending→verified/mismatch）与确认门控
- DCP v0.3 串口绑定与 mcp-gateway 将串口设备暴露为 MCP 服务
- 与官方 Rust SDK（rmcp）的兼容性测试套件

## 适用场景

- 让微控制器/传感器以 MCP 工具形式暴露给 AI 客户端
- 通过串口或 HTTP 将物理设备接入 Claude 等客户端
- 为设备工具实现租约、幂等与危险操作确认等保护机制

## 场景标签

 · 领域:开发者工具/AI 协议基础设施

## 证据(README 行号)

> L3: A minimal Rust MCP stack for devices: `no_std`, no heap, sans-IO. A
> L38: |`mcp_rs`|The MCP server, for microcontrollers and computers: `no_std`, no heap, no `unsafe`. Serves any `Device` o

## 星数曲线

```mermaid
xychart-beta
    title "EmilLindfors/mcp 星数(近 2 点)"
    x-axis ["2026-12-21", "2027-01-02"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-21 18 → 2027-01-02 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `84d3b874668d` · [字段定义](../../DATASET.md)*
