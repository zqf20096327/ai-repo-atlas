# Puzzaks/PAIOS

⭐ 181 · Dart · Unlicense · 推送 2026-12-30 · [GitHub](https://github.com/Puzzaks/PAIOS) · [官网](https://puzzak.page) · 个人维护

**Android 离线 AI 助手：Gemini Nano 与本地 GGUF 双引擎**

面向 Android 设备的本地 AI 助手应用，默认通过 Google AICore 运行 Gemini Nano，也可切换到 llama.cpp 运行本地 GGUF 模型（支持 Vulkan GPU 与实验性 NPU）。可作为系统数字助手，提供屏幕上下文、悬浮聊天气泡、M3x Mesh IPC 工具链、远程 MCP 接入，并能将手机开放为 OpenAI 兼容的局域网 API 服务器。在线功能（模型下载、云搜索等）默认关闭需手动开启。要求 Android 13+（GGUF）或 Android 14+ 8GB 内存（AICore）。通过 Google Play、GitHub Releases、F-Droid 仓库等渠道分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双引擎：Google AICore（Gemini Nano）与本地 GGUF（llama.cpp）
- 本地 GGUF 支持 Vulkan GPU 层卸载与 KV cache 量化
- 可开放为 OpenAI 兼容局域网 API（:11435）
- 支持 6 种语言界面与 23 页离线文档浏览器

## 适用场景

- 在 Android 手机上 100% 离线运行大模型对话
- 将手机设为系统数字助手并跨应用悬浮对话
- 把手机作为局域网内 OpenAI 兼容 API 服务器
- 在无锁定引导加载程序的设备上运行开源 GGUF 模型

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3:  A 100% offline, private, and powerful on-device AI assistant for Android
> L31: PAIOS puts fast, private, **100% offline AI** in your pocket — with zero mandatory accounts or cloud lock-in. Run *
> L35: - **Dual On-Device Engines — AI Core & Local GGUF (`v1.11.0`)**

## 星数曲线

```mermaid
xychart-beta
    title "Puzzaks/PAIOS 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-19", "2026-12-21", "2026-12-27", "2026-12-31"]
    y-axis "stars" 174 --> 182
    line [175, 176, 177, 178, 180, 181]
```

2026-12-02 175 → 2026-12-31 181（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8bb765448cee` · [字段定义](../../DATASET.md)*
