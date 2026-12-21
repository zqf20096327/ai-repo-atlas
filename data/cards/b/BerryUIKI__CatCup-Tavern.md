# BerryUIKI/CatCup-Tavern

⭐ 67 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/BerryUIKI/CatCup-Tavern) · [官网](https://berryuiki.github.io/CatCup-Tavern/) · 个人维护 · 中文 README

**兼容 SillyTavern 格式的本地优先 AI 角色扮演客户端**

本地优先的角色扮演客户端：一个 Fastify 服务器提供浏览器、局域网与 Windows 桌面三种形态，角色卡、聊天记录、世界书与预设均以普通文件（PNG/JSON/JSONL）存储。支持五种请求协议接入 OpenAI/Anthropic/Gemini/Ollama 等端点，实现完整的世界书扫描管线、分组聊天、滚动摘要记忆、SSE 流式输出与上下文检查器。与 SillyTavern 生态的格式互通是硬约束，STscript、扩展、视觉输入等尚未支持，Windows 安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 数据全部以文件存储，PNG/JSON 卡片、JSONL 聊天可跨客户端免导出迁移
- 五种请求协议覆盖 OpenAI、Anthropic、Gemini、原生 Ollama 与自定义端点
- 完整世界书扫描管线与展示装配提示词的上下文检查器
- 浏览器、局域网与桌面应用共用同一服务器实现

## 适用场景

- 把现有 SillyTavern 角色卡与聊天记录迁移到新客户端继续使用
- 在局域网多设备（含手机 Telegram）上与角色对话
- 通过世界书扫描与上下文检查器调试提示词装配

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L8: A **local-first AI roleplay client**: one Fastify server, three shapes — a browser tab, your LAN and a
> L133: **Providers.** Five request protocols — OpenAI Chat Completions, the OpenAI Responses API, Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "BerryUIKI/CatCup-Tavern 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 91
    line [7, 12, 19, 35, 42, 52, 64, 72, 82, 83, 84, 74, 67, 67]
```

2026-11-22 7 → 2026-12-21 67（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5e7f3508b3d8` · [字段定义](../../DATASET.md)*
