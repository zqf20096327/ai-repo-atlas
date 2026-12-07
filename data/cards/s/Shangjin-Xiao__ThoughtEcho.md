# Shangjin-Xiao/ThoughtEcho

⭐ 51 · Dart · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Shangjin-Xiao/ThoughtEcho) · [官网](https://note.shangjinyun.cn) · 个人维护 · 中文 README

**本地优先的跨平台灵感笔记应用，AI 整理摘录**

基于 Flutter 开发的跨平台（Windows/Android/iOS）灵感笔记与摘录应用，数据本地存储于 SQLite，API 密钥经 flutter_secure_storage 加密。AI 部分：多 Provider 架构（OpenAI 兼容协议，预置 DeepSeek、Ollama、OpenAI、Gemini、Claude 等），带跨会话长期记忆的 Thoughter agent、AI 问答、周/月洞察报告与分享卡片生成。AI 配置为可选项；支持 LocalSend 局域网同步与 WebDAV 备份，多语言界面含简繁中文。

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

- Thoughter AI agent 具备跨会话长期记忆与工具调用
- OpenAI 兼容多 Provider 架构，预置 7 个服务商
- 本地优先：SQLite 存储、生物识别隐藏笔记、无追踪
- LocalSend 局域网直传与 WebDAV 云备份双通道同步

## 适用场景

- 随手记录灵感并摘录阅读内容，交给 AI 整理归档
- 生成周/月回顾报告与写作趋势分析
- 多设备间局域网同步笔记并备份到 WebDAV
- 将笔记一键生成可分享的 AI 卡片

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L48: > **ThoughtEcho（心迹）** 是一款优雅、本地优先、AI 赋能的跨平台灵感笔记与知识摘录应用。
> L54: - 💡 **Thoughter AI Agent & Long-Term Memory**: Multi-provider AI architecture (OpenAI, DeepSeek, Ollama, Gemini, Cl
> L136:  Windows, Android, iOS (Web is not supported)

## 星数曲线

```mermaid
xychart-beta
    title "Shangjin-Xiao/ThoughtEcho 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-29", "2026-12-05", "2026-12-07"]
    y-axis "stars" 48 --> 52
    line [49, 51, 50, 51, 51]
```

2026-11-07 49 → 2026-12-07 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `cd217d2fab7e` · [字段定义](../../DATASET.md)*
