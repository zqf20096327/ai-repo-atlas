# jeikl/JeikCode

⭐ 86 · Rust · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/jeikl/JeikCode) · [官网](https://jeikcode.top) · 个人维护 · 中文 README

**面向复杂工程开发的 Rust 跨平台 AI 编码 Agent**

以纯 Rust 编写的开源 AI Coding Agent，针对高复杂度生产软件工程场景。核心机制包括：基于 Tree-Sitter 的语义代码图谱（覆盖 12+ 语言）、append-only 字节不变性实现的 KV-Cache 保护、约 9k token 的精简系统提示，以及 TUI/WebUI/Tauri 桌面/后台守护进程/OpenWrt 路由器的多端形态。原生支持 OpenAI Chat/Responses、Anthropic、Gemini、Ollama 五种协议格式，并对外暴露 OpenAI/Anthropic/Gemini 兼容服务端点。许可为非商业+署名强制，商业用途需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Tree-Sitter 的语义代码图谱，支持业务自然语言查询代码
- append-only 字节不变性机制实现 KV-Cache 保护
- 支持 TUI/WebUI/桌面/守护进程/OpenWrt 路由器多平台形态
- 原生接入 5 种协议格式并暴露三协议兼容网关端点

## 适用场景

- 在高复杂度代码库中进行 AI 辅助的代码阅读与修改
- 通过业务自然语言检索理解陌生代码
- 在 NAS、软路由等无头设备上以 CLI 运行编码 Agent
- 为其他工具提供 OpenAI/Anthropic/Gemini 兼容的网关端点

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L34: **JeikCode** is a next-generation, cross-platform, full-featured open-source AI Coding Agent built natively in pure
> L41: - 🔄 **Native Support for 5 Industry Protocols**: Seamlessly integrates `OpenAI Chat`, `OpenAI Responses`, `Anthropi

## 星数曲线

```mermaid
xychart-beta
    title "jeikl/JeikCode 星数(近 21 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 47 --> 90
    line [58, 50, 58, 61, 64, 65, 67, 69, 70, 73, 74, 75, 77, 78, 80, 81, 84, 85, 86, 87, 86]
```

2026-11-02 58 → 2026-12-05 86（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `90047dd333de` · [字段定义](../../DATASET.md)*
