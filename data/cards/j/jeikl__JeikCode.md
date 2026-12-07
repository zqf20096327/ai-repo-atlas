# jeikl/JeikCode

⭐ 87 · Rust · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/jeikl/JeikCode) · [官网](https://jeikcode.top) · 个人维护 · 中文 README

**面向生产级工程的 Rust 跨平台 AI 编程 Agent**

以纯 Rust 实现的开源编码 Agent，面向高复杂度生产软件工程。核心机制包括基于 Tree-Sitter 的语义代码图谱（支持 12+ 语言与业务词汇表查询）、通过 append-only 字节不可变策略保护 KV-Cache、约 9k token 的最小提示词设计，以及文件编辑的状态机原子保护与回滚检查点。提供 TUI、WebUI、Tauri 桌面端、后台守护进程与 OpenWrt 路由器多端形态，通过 OpenAI/Anthropic/Gemini 四种协议格式接入模型。采用非商业+署名许可，商用需授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Tree-Sitter 的语义代码图谱，覆盖 12+ 编程语言
- append-only 字节不可变机制实现 98–99% KV-Cache 保护
- 支持 TUI/WebUI/桌面/OpenWrt 多端运行（x86_64/aarch64）
- 原生支持 OpenAI、Anthropic、Gemini 协议格式并暴露兼容网关端点

## 适用场景

- 在终端或桌面端对复杂代码库进行 AI 辅助编码与代码评审
- 在 NAS、软路由等无头设备上通过 CLI 运行编码 Agent
- 需要控制上下文膨胀与缓存开销的长会话工程场景
- 通过兼容端点将工具（如翻译插件）接入模型服务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L34: **JeikCode** is a next-generation, cross-platform, full-featured open-source AI Coding Agent built natively in pure
> L39: - 📱 **Omni-Platform Workflows & Unified Agent**: Full coverage across terminal TUI, modern WebUI, Tauri desktop app
> L41: - 🔄 **Native Support for 4 Industry Protocols**: Seamlessly integrates `OpenAI Chat`, `OpenAI Responses`, `Anthropi

## 星数曲线

```mermaid
xychart-beta
    title "jeikl/JeikCode 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 47 --> 90
    line [50, 58, 61, 64, 65, 67, 69, 70, 73, 74, 75, 77, 78, 80, 81, 84, 85, 86, 87, 86, 87, 87]
```

2026-11-07 50 → 2026-12-07 87（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3120a12a88ff` · [字段定义](../../DATASET.md)*
