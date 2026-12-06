# jakobdylanc/llmcord

⭐ 847 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/jakobdylanc/llmcord) · 个人维护

**把 Discord 变成多人协作 LLM 聊天前端的机器人**

单文件 Python Discord 机器人（约 300 行），将 Discord 转为协作式 LLM 前端：通过 @ 机器人发起对话、以回复链作为会话历史（存储在 Discord 内，无需数据库），支持分支对话、线程延续、DM 自动续聊、/model 切换模型、图片与文本附件、流式输出、系统提示自定义、权限配置与热重载配置。仅支持 OpenAI /v1/chat/completions 兼容 API，可通过 git clone 源码或 docker compose 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回复链即会话历史，全部存储在 Discord，无需数据库
- /model 命令切换模型，支持远程与本地多种后端
- 支持图片附件（vision 模型）与 .txt/.py 等文本文件附件
- 1 个 Python 文件约 300 行，完全异步，配置热重载

## 适用场景

- 在 Discord 服务器里和朋友一起与 LLM 对话
- 利用回复链分支和续接他人的对话
- 搭配 LM Studio 或 Ollama 使用本地模型聊天

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: llmcord transforms Discord into a collaborative LLM frontend. It works with practically any LLM, remote or locally h
> L82: |**providers**|Add the LLM providers you want to use, each with a `base_url` and optional `api_key` entry. Popular 

## 星数曲线

```mermaid
xychart-beta
    title "jakobdylanc/llmcord 星数(近 14 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 834 --> 848
    line [835, 840, 841, 842, 843, 844, 843, 844, 843, 844, 845, 846, 847, 847]
```

2026-11-06 835 → 2026-12-06 847（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `60a369076797` · [字段定义](../../DATASET.md)*
