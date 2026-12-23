# agentscope-ai/QwenPaw

⭐ 38,665 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/agentscope-ai/QwenPaw) · [官网](http://qwenpaw.agentscope.io/) · 组织维护 · 中文 README

**可自托管的个人 AI 助手：本地/云部署，多渠道接入**

面向个人用户的 AI 助手框架，支持本地或云端部署，通过钉钉、飞书、微信、Discord、Telegram、QQ 等多渠道对话。内置三层记忆机制（工作上下文、完整历史、基于 ReMe 的自演进知识库）、内核级沙箱与工具防护等安全模块、多 Agent 并行与 ACP 协议、插件与 Skill 扩展体系及 MCP 集成。内置 QwenPaw Local 运行时可离线运行（无需 API key），也可接入 Ollama、LM Studio 或 14+ 云端提供商。提供 pip、脚本、Docker、桌面应用等多种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.0 天,年发版 100,246 位贡献者
- 涨星:近 1 天 **+60**(自 20261016 起算)
- 安装:pypi 包 `qwenpaw` 月下载 15,362
- 平台:— · 协议:MCP / OLLAMA

## 能力要点

- 三层记忆：工作上下文、完整历史、自演进个人知识库
- 内置 QwenPaw-Flash 模型（2B/4B/9B/35B-A3B/27B）与本地运行时，无 API key 可运行
- 内核级沙箱、Tool Guard、Skill Scanner 等安全机制
- 钉钉/飞书/微信/Discord/Telegram/QQ 等多渠道接入

## 适用场景

- 在本地部署一个不忘记对话历史的个人助手
- 把提醒、新闻摘要等定时任务推送到聊天渠道
- 通过插件与 Skill 扩展文档处理、浏览器等能力

## 场景标签

`AI 助手` `聊天机器人` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L26: Your personal AI assistant — deploy locally or in the cloud, extend with Skills & Plugins, connect across every cha
> L31: |**Local or cloud, runs free**|QwenPaw-Flash models (2B / 4B / 9B / 35B-A3B / 27B) trained for agent tasks. Built-i
> L71: pip install qwenpaw

## 星数曲线

```mermaid
xychart-beta
    title "agentscope-ai/QwenPaw 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 38039 --> 38831
    line [38105, 38134, 38202, 38231, 38263, 38281, 38314, 38355, 38405, 38457, 38493, 38515, 38540, 38570, 38655, 38697, 38731, 38749, 38765, 38381, 38416, 38476, 38519, 38550, 38576, 38630, 38665]
```

2026-11-24 38,105 → 2026-12-23 38,665（+560）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4592864a63b6` · [字段定义](../../DATASET.md)*
