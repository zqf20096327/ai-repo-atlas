# ubopod/ubo_app

⭐ 95 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/ubopod/ubo_app) · [官网](https://getubo.com) · 组织维护

**面向嵌入式平台的硬件集成 agentic 应用开发与运行平台**

Ubo App 为开发者在 Raspberry Pi 等嵌入式设备上开发和运行硬件集成的 agentic 体验提供统一接口与工具，覆盖 web、移动、手表、嵌入式多端。提供设备 GUI、Web UI、gRPC 远程 API、MCP 工具网关、本地与云端语音控制（VOSK/Moonshine/Piper/KoKoro）、WiFi 配网、红外与传感器控制等能力，支持 Docker 化应用一键安装（含 Ollama、Home Assistant 等）。目前仅支持 Raspberry Pi OS Bookworm/Debian 12；可购买 Ubo Pod 开发套件或在裸 Raspberry Pi 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 跨 web/移动/手表/嵌入式的统一接口，gRPC 远程 API（端口 50053）
- MCP 工具托管与网关，安装器同时配置 uv/uvx 与 Node.js/npx 运行时
- 本地与云混合语音控制栈（VOSK、Moonshine、Piper、KoKoro）及可配置唤醒词
- ESP32 卫星板与 iOS/watchOS/Android/Wear OS 客户端（实验性，需源码构建）

## 适用场景

- 在 Raspberry Pi 上开发带屏幕、麦克风、传感器交互的硬件应用
- 通过语音与自然语言调用工具控制设备功能
- 搭建可远程访问的家庭自托管设备控制面板
- 为 agentic 体验接入 ESP32 扩展屏与音频硬件

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L18: Ubo App provides a unified and universal interface (across web, mobile, watch, embedded) and tools for developing a
> L63:  - Give developers and agents tools to build multi-modal UX
> L94: - MCP tool hosting and gateway

## 星数曲线

```mermaid
xychart-beta
    title "ubopod/ubo_app 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-28"]
    y-axis "stars" 93 --> 96
    line [94, 95, 95]
```

2026-11-29 94 → 2026-12-28 95（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `3ada0dd973c1` · [字段定义](../../DATASET.md)*
