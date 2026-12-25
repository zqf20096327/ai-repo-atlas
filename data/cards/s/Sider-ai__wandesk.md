# Sider-ai/wandesk

⭐ 73 · JavaScript · ISC · 推送 2026-12-23 · [GitHub](https://github.com/Sider-ai/wandesk) · [官网](https://wandesk.ai) · 组织维护 · 中文 README

**本地优先的 AI 桌面：内置 Agent 可代写应用**

基于 Electron + Node 22 的本地优先 AI 桌面环境，所有文件、per-app `node:sqlite` 数据与对话保存在本机 `~/.wandesk/`，不依赖云账户。核心机制：单运行时本地内核提供 HTTP/WebSocket API 与按应用隔离的 `<app_id>.localhost` origin；预装 16 个可编辑源码应用，每个应用同时提供 `web/` 产物与 `src/` 源码，可通过内置助手或外部工具修改并热重载重建。模型配置为 BYOK，API key 本地存储。macOS 提供 Apple Silicon 安装包，也可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个内置应用均附带可编辑源码，支持修改后热重载重建
- Electron 原生视觉操作：capturePage + sendInputEvent 驱动桌面，无需屏幕录制/辅助功能权限
- 任意语言本地应用后端：app.json 声明 server 进程，自动端口分配与反向代理
- 纯 BYOK 模型配置，预设 OpenAI/Anthropic/Gemini/DeepSeek/OpenRouter/Ollama

## 适用场景

- 让内置 Agent 直接生成或修改桌面应用源码
- 本地保存文件与对话、不使用云账户的桌面工作环境
- 用 Python/Go/Rust 等任意语言为应用编写本地后端
- 通过 Aurora Capsule 让 AI 操控表格等已有应用界面

## 场景标签

`编码 Agent` `AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Open-source, local-first AI desktop OS — Electron + Node 22 + `node:sqlite`, 16 editable apps, and native visual d
> L17: - **Electron Native Vision Operator**: Pixel-accurate `capturePage` + trusted `sendInputEvent` control with the flo

## 星数曲线

```mermaid
xychart-beta
    title "Sider-ai/wandesk 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-10", "2026-12-21", "2026-12-25"]
    y-axis "stars" 72 --> 76
    line [73, 74, 75, 74, 73, 73]
```

2026-11-26 73 → 2026-12-25 73（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `169ab3def5f5` · [字段定义](../../DATASET.md)*
