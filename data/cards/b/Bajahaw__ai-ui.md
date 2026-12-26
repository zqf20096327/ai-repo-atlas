# Bajahaw/ai-ui

⭐ 28 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Bajahaw/ai-ui) · [官网](https://bajahaw.com/blogs/better-ai-chat.html) · 个人维护

**自托管的轻量多用户 AI 聊天界面**

用 React 与 Golang 构建的 AI 聊天界面，支持会话、历史、编辑与分支，多用户登录，接入 OpenAI 兼容的提供商，并可通过 ChatGPT 账号登录将其作为提供商连接；提供 Tools/MCP 集成、文档检索与暗/亮主题。以 Docker 镜像分发，官方称资源占用约 30MB；ENCRYPTION_KEY 为必需配置，丢失后已存 API key 与 token 无法恢复，注册默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多提供商支持（OpenAI 兼容接口）与 ChatGPT 账号登录接入
- Tools/MCP 集成与文档检索
- 多用户支持与默认关闭的注册机制
- Docker 单容器部署，持久化需绑定 /app/data

## 适用场景

- 自托管一个轻量的团队/个人聊天界面
- 把多个 OpenAI 兼容后端与 ChatGPT 账号接入同一入口
- 需要多用户与多会话分支管理的聊天部署

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Lightweight AI chat interface built with React and Golang.
> L13: - Multi-provider AI support (OpenAI compatible ones)
> L31: docker run -d -p 8080:8080 -e ENCRYPTION_KEY --name ai-ui ghcr.io/bajahaw/ai-ui:latest

## 星数曲线

```mermaid
xychart-beta
    title "Bajahaw/ai-ui 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-12", "2026-12-26"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-27 27 → 2026-12-26 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d55fe06cf91a` · [字段定义](../../DATASET.md)*
