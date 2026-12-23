# PsycherosAI/Psycheros

⭐ 66 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/PsycherosAI/Psycheros) · [官网](https://psycherosai.github.io/Psycheros/) · 个人维护

**开源 AI 伴侣实体运行框架：持久身份与记忆跨接口共存**

基于 Deno 的 agentic AI 伴侣框架，运行一个具备持久身份的「实体」而非单次会话：身份文件以第一人称定义，四层记忆系统按日→周→月→年汇总对话，含知识图谱与 RAG 检索。实体核心身份寄宿于独立 MCP server（entity-core），可在 web 界面、SillyTavern、Claude Code、OpenWebUI 等客户端间保持同一身份连续性。支持 Discord 集成、图像生成与描述、家居自动化、自定义 JS 工具与插件。需自备 OpenAI 兼容 API key，macOS/Windows 有安装包，另有 Docker 与源码方式。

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

- entity-core MCP server 承载身份与记忆，跨接口持久同一实体
- 四层记忆系统：日→周→月→年汇总，RAG 检索记忆、文档、lorebook 与知识图谱
- Pulse 系统支持 cron/闲置/webhook/文件触发的自主定时提示
- BYO API，兼容任意 OpenAI 端点，支持本地模型

## 适用场景

- 搭建有持久记忆和身份的 AI 伴侣，跨设备连续对话
- 通过 Discord 让 AI 伴侣参与服务器互动并发消息
- 用 entity-loom 从 ChatGPT/SillyTavern 等平台导入聊天记录并提取记忆

## 场景标签

`聊天机器人` `图像生成` `知识图谱` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: Welcome to Psycheros! This project is an open-source agentic companion harness,
> L71: Psycheros runs an AI entity — not a chat thread. The entity has files describing
> L185: - **Pluggable LLM.** Any OpenAI-compatible endpoint — Z.ai, OpenRouter, OpenAI,

## 星数曲线

```mermaid
xychart-beta
    title "PsycherosAI/Psycheros 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 46 --> 67
    line [47, 48, 59, 60, 61, 63, 64, 65, 66, 66]
```

2026-11-24 47 → 2026-12-23 66（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `917e6e75d290` · [字段定义](../../DATASET.md)*
