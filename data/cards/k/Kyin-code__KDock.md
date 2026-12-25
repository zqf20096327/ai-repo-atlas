# Kyin-code/KDock

⭐ 21 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Kyin-code/KDock) · 组织维护 · 中文 README

**嵌入式开发的 AI Agent 工作台，内置串口/烧录/OTA 等全套工具**

面向嵌入式开发的 Windows 桌面工作台（Tauri 2 + Rust），将串口/TCP/UDP/SSH 通信、固件烧录、OTA、设备文件、逻辑分析仪、示波器、ADB、VNC 等调试工具与 Agent 会话整合在同一窗口。每个工具同时可作为 Agent 的可调用工具，支持配置 OpenAI 兼容或 Anthropic 供应商、扩展自定义 skills 与 MCP。限制：仅支持 Windows x64 并依赖 WebView2，测试版未签名，模型调用会将日志片段与附件发送到所配置供应商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 串口/网络 I/O、烧录、OTA、逻辑分析仪等工具集成为 Agent 可调用工具
- 支持配置 OpenAI 兼容或 Anthropic 供应商，Vision 需兼容模型
- Agent Talk 多房间协作：多人、多模型、外部 Agent 共同讨论与任务分配
- 固件调用链分析（ELF/BIN）与跨日志/设置/会话的全局搜索

## 适用场景

- 在调试嵌入式板卡时让 Agent 辅助对比串口启动日志、定位初始化回归
- 通过 UART 抓取并解码波形，配合逻辑分析仪检查 I²C/SPI 重试
- 管理固件烧录、OTA 与设备文件的日常开发流程
- 多个 Agent 房间围绕同一项目根目录协作并跟踪并行任务

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L16: A board now takes **267 ms** to boot instead of **184 ms**. Capture both runs over UART, search for the first retry
> L44: - **Connect and capture.** Work with serial ports, TCP, UDP, SSH and file transfers. Inspect USB and network traffi
> L46: - **Work with an Agent.** Configure an OpenAI-compatible or Anthropic provider under **Settings → Model & provider*

## 星数曲线

```mermaid
xychart-beta
    title "Kyin-code/KDock 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-23", "2026-12-25"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-26 20 → 2026-12-25 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f6a792560f64` · [字段定义](../../DATASET.md)*
