# Kyin-code/KDock

⭐ 21 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Kyin-code/KDock) · 组织维护 · 中文 README

**面向嵌入式开发的 Windows AI Agent 工作台，内置全套调试工具**

KDock 是运行于 Windows x64 的嵌入式开发工作台，以 Tauri 2 + Rust 构建：提供串口/TCP/UDP/SSH 多标签通信、逻辑分析仪、SCPI 示波器、烧录与固件升级（OpenOCD/J-Link/pyOCD 等）、ELF/BIN 运行时调用图、ADB、OCR 与可视化标注。其每个工具同时作为 Agent 工具暴露，Agent 支持接入 OpenAI 兼容或 Anthropic 提供方、本地技能（.kdock/skills）与 MCP 服务器，敏感操作经审批中心确认。安装方式为便携 ZIP 或安装包 EXE，依赖 WebView2 Runtime；当前为滚动预发布版本，构建未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 串口/TCP/UDP/SSH 多标签连接与高精度定时发送、双模式日志对比
- 烧录与固件升级支持 OpenOCD、J-Link、STM32CubeProgrammer、pyOCD、WCH-Link 及 ESP32/STM32 ROM bootloader
- Agent + Skills + MCP Studio：接入 OpenAI 兼容/Anthropic 提供方，敏感操作有审批中心
- 内置逻辑分析仪（sigrok-cli + DSView 解码器）、OCR、可视化标注与本地多 Agent 讨论室

## 适用场景

- 通过 UART 捕获并对比两次启动日志定位性能回退
- 一站式完成串口调试、烧录、OTA 与固件调用链分析
- 让 Agent 调用工具读取图像标注、解析 PDF/Office 文档辅助调试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A Windows workbench for embedded development**
> L39: - **Flashing & firmware upgrade**: External probes (OpenOCD, J-Link, STM32CubeProgrammer, pyOCD, WCH-Link, AURIX), 
> L43: - **AI Agent + Skills & MCP Studio**: Connect OpenAI-compatible or Anthropic providers under **Settings → Model & p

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0e272428d394` · [字段定义](../../DATASET.md)*
