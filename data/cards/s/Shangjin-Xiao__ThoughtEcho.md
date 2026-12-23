# Shangjin-Xiao/ThoughtEcho

⭐ 51 · Dart · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Shangjin-Xiao/ThoughtEcho) · [官网](https://note.shangjinyun.cn) · 个人维护 · 中文 README

**面向个人记录者的本地优先 AI 灵感笔记应用**

基于 Flutter 的跨平台（Windows/Android/iOS）灵感笔记与摘录应用，数据本地存储于 SQLite，可选 WebDAV 与 LocalSend 局域网同步。AI 部分采用 OpenAI 兼容多服务商架构（预设含 Ollama、OpenAI、DeepSeek 等），提供带跨会话长期记忆的 Thoughter Agent、周期性洞察报告与 AI 摘录卡片生成（21 模板）。支持生物识别隐藏笔记加密；Web 平台不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Thoughter Agent 具备跨会话长期记忆与后台 Dreaming 反思机制
- OpenAI 兼容多服务商架构，支持主/轻量或按功能分配模型
- LocalSend 局域网直连同步 + WebDAV 云同步（含 AI 聊天记录与记忆）
- 生物识别（指纹/Face ID/Windows Hello）保护隐藏笔记

## 适用场景

- 随手记录灵感并让 AI 自动整理摘录的作者与来源
- 在多设备间同步个人笔记且保持数据本地持有
- 将笔记一键生成分享卡片或生成周期性回顾报告

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L48: > **ThoughtEcho（心迹）** 是一款优雅、本地优先、AI 赋能的跨平台灵感笔记与知识摘录应用。
> L54: - 💡 **Thoughter AI Agent & Long-Term Memory**: Multi-provider OpenAI-compatible AI architecture (Ollama Cloud/Local
> L124:  openai_dart OpenAI-compatible protocol (Presets: Ollama Cloud/Local, OpenAI, OpenRouter, DeepSeek, SiliconFlow, Z

## 星数曲线

```mermaid
xychart-beta
    title "Shangjin-Xiao/ThoughtEcho 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-05", "2026-12-12", "2026-12-18", "2026-12-23"]
    y-axis "stars" 49 --> 52
    line [51, 50, 51, 50, 51, 51]
```

2026-11-24 51 → 2026-12-23 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `acadf9373f6b` · [字段定义](../../DATASET.md)*
