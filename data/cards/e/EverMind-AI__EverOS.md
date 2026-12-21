# EverMind-AI/EverOS

⭐ 14,119 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/EverMind-AI/EverOS) · [官网](https://evermind.ai/everos) · 组织维护 · 中文 README

**给各 AI Agent 提供共享本地长期记忆的 Markdown 记忆层**

EverOS 为多个 AI Agent 提供一个共享的本地持久记忆层：记忆以纯 Markdown 文件写入 ~/.everos/，配合 SQLite 与 LanceDB 同步，支持按 user_id/app_id/project_id 隔离。通过插件、MCP 端点或本地 HTTP API v2 接入 Claude Code、Cursor、Codex、Dify 等 30+ 环境；需要 Python 3.12+ 与一个 OpenRouter API key，嵌入/重排/多模态能力需额外配置对应服务。自报 LoCoMo 94.61%、LongMemEval 94.00% 召回基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.9 天,年发版 19,9 位贡献者
- 涨星:近 1 天 **+18**(自 20261016 起算)
- 安装:pypi 包 `everos` 月下载 20,408
- 平台:— · 协议:MCP

## 能力要点

- 记忆以可编辑 Markdown 落盘，可用 Git 追踪/Obsidian 浏览
- 一个记忆层跨 Claude Code、Cursor、Dify 等 30+ Agent 环境
- 本地栈 Markdown+SQLite+LanceDB，无需 MongoDB/Redis/外部向量集群
- 支持文本、图像、PDF、音频、Office 文件多模态摄入

## 适用场景

- 让多个编码 Agent 共享同一份偏好与上下文记忆
- 把长期记忆接入自建应用或智能体（HTTP API/SDK）
- 车载、可穿戴、机器人等硬件场景的按用户隔离记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Give every AI agent you already use one shared, local-first memory—starting today.**
> L22: One shared memory layer across **30+ coding agents, personal agent hosts, workflow platforms, and observability sta
> L121: Run EverOS locally and integrate long-term memory directly into your own apps, agents, or devices via HTTP API v2 

## 星数曲线

```mermaid
xychart-beta
    title "EverMind-AI/EverOS 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 13945 --> 14134
    line [13960, 13969, 13980, 14003, 14012, 14015, 14019, 14027, 14033, 14038, 14045, 14049, 14054, 14059, 14064, 14081, 14087, 14085, 14091, 14097, 14088, 14102, 14109, 14111, 14114, 14119]
```

2026-11-22 13,960 → 2026-12-21 14,119（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2e1a22a974e9` · [字段定义](../../DATASET.md)*
