# rar-file/surf

⭐ 37 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/rar-file/surf) · [官网](https://surf.rar.md) · 个人维护

**自托管 AI 聊天客户端：浏览器/终端与本地或云端模型对话**

运行在本机上的自托管 AI 聊天客户端，提供 Web UI 与终端 CLI 两种界面，聊天记录以明文文件存于本地 .surf/ 目录。模型侧支持 Ollama 本地运行，或使用 OpenAI/Claude/OpenRouter API key，任何兼容 OpenAI API 的服务均可接入。功能包括回答前联网检索并展示来源页面、自然语言驱动的浏览器自动化 agent、跨会话记忆（可删除）、以及基于 skills/ 目录 SKILL.md 文件的可扩展技能（内置 5 个，共 35 个槽位）。需 Python 3.10+，Mac/Linux 用 bash 脚本启动，Windows 用 bat 脚本启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Ollama 本地模型与 OpenAI/Claude/OpenRouter API，兼容任何 OpenAI API 服务
- 浏览器自动化 agent：英文自然语言下达任务，真实浏览器操作页面
- 回答前联网检索并展示来源页面
- SKILL.md 文件格式自定义技能，聊天/记忆/密钥以本地明文文件存储

## 适用场景

- 在本机私有环境下与多种模型聊天，聊天记录不出本地
- 给 agent 一个英文任务让它自动操作浏览器完成
- 接入已有的 OpenAI 兼容 API 服务作为聊天前端

## 场景标签

`聊天机器人` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: surf is an AI chat that runs on your own machine. Pick any model and talk to it in your browser or your terminal. Yo
> L9: - **Any model you like.** Run one on your own machine with Ollama, or bring a key for OpenAI, Claude or OpenRouter. 
> L11: - **Drives a browser.** Give it a job in plain English. It opens a real browser, looks at the page and works throug

## 星数曲线

```mermaid
xychart-beta
    title "rar-file/surf 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-25", "2026-12-26"]
    y-axis "stars" 36 --> 39
    line [37, 38, 37, 37]
```

2026-11-27 37 → 2026-12-26 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1f1d34cc5a98` · [字段定义](../../DATASET.md)*
