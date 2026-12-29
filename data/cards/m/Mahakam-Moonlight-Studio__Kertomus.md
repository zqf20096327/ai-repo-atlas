# Mahakam-Moonlight-Studio/Kertomus

⭐ 13 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Mahakam-Moonlight-Studio/Kertomus) · [官网](https://mahakam-moonlight-studio.github.io/Kertomus/) · 组织维护

**本地优先的 AI 写作工作室：聊天、故事圣经与段落找回**

面向小说作者的桌面写作应用（Windows/macOS/Linux，Electron + React + SQLite），单窗口内整合多模型聊天、结构化 Story Bible、三幕大纲板、章节管理与写作统计。关键机制：AI 重写与手动保存会先将被替换文本移入 Text Dump 回收站，可预览、复制或恢复，恢复前需确认以防覆盖；Agent 通过工具读取全部设定后执行修订遍（Line edit/Continuity/Pacing/Dialogue）。数据存本地，密钥存 OS 凭据库，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Text Dump 段落回收站：AI 编辑替换的原文可预览并恢复
- 多提供方接入：OpenAI/Anthropic/OpenRouter/Groq/Ollama/LM Studio 及任意 OpenAI 兼容端点
- Story Bible 以数据记录存储设定，Agent 可用原生工具一次性读取
- 插件/MCP 桥/Skills 需逐一代码审批后启用

## 适用场景

- 在本地编写长篇小说并维护角色与世界设定
- 让 AI 编辑重写段落后随时找回被替换的原文
- 接入自己已付费的模型或本地 Ollama/LM Studio
- 生成投稿用的标准稿 DOCX 与 query letter

## 场景标签

`AI 写作` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: Kertomus is a free, open-source, local-first AI writing studio for Windows,
> L34: 31 seconds, no voice-over, three modes in one window: **Chat** with any model,
> L73: |**The model you already pay for**|OpenAI, Anthropic, OpenRouter, Groq, Ollama, LM Studio, or any OpenAI-compatible

## 星数曲线

```mermaid
xychart-beta
    title "Mahakam-Moonlight-Studio/Kertomus 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-26 12 → 2026-12-29 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `2aac76a0cb55` · [字段定义](../../DATASET.md)*
