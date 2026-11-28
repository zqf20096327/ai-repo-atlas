# lewis-hui1202/WPS-AI

⭐ 98 · JavaScript · MIT · 推送 2026-10-29 · [GitHub](https://github.com/lewis-hui1202/WPS-AI) · [官网](https://wps-ai.llteac.cn/) · 个人维护 · 中文 README

**给 WPS Office 四端挂多家大模型、AI 直接读写文档的助手插件**

一个兼容 WPS 文字/表格/演示/PDF 四端的 TaskPane AI 助手插件。核心机制是 AI 通过工具调用直接读写文档，提供预览确认与直接写入两档安全模式，并带硬锁文档、per-turn 备份回退、改动记录等安全设计。接入侧支持 6 类协议原生适配与 15 条预设供应商，可同时挂多家切换；另提供双向 MCP（向 Claude Code/Cursor 等暴露 WPS 工具，也可接入外部 MCP 服务）。以各平台安装包分发，内置 Node 运行时；仅支持桌面版 WPS，不支持 WebOffice 与移动端，且对 WPS 26884+ 版本存在待修复兼容问题。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 通过工具调用直接读写文字/表格/演示/PDF 文档
- 6 类协议原生适配 + 15 条预设供应商，可同时挂多家
- 双向 MCP：暴露 WPS 工具给外部 agent，也可接入外部 MCP 服务
- 预览确认/直接写入两档安全 + 文档硬锁与自动备份回退

## 适用场景

- 在 WPS 里让 AI 直接生成、改写、润色、翻译文档
- AI 生成公式、美化表格、大纲生成 PPT
- PDF 对照翻译与全文总结
- 把 WPS 能力作为 MCP 工具接入 Claude Code/Cursor 等外部 agent

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  一个 TaskPane 兼容 WPS 文字 / 表格 / 演示 / PDF 四端的 AI 助手，挂多家 AI（Codex / OpenAI / Anthropic / Gemini / Azure / OpenAI 兼容），AI 
> L26: |文字 / 表格 / 演示 / PDF 四端共用一套 TaskPane，宿主自动分发|Codex / OpenAI / Anthropic / Gemini / Azure / OpenAI Responses + 本地 Olla
> L94: - **预览确认模式** vs **AI 直接写入模式**：两档安全

## 星数曲线

```mermaid
xychart-beta
    title "lewis-hui1202/WPS-AI 星数(近 14 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-18", "2026-11-23", "2026-11-26", "2026-11-28"]
    y-axis "stars" 76 --> 100
    line [78, 79, 81, 82, 84, 86, 78, 92, 93, 94, 95, 96, 98, 98]
```

2026-10-26 78 → 2026-11-28 98（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `d752c8a8a8d6` · [字段定义](../../DATASET.md)*
