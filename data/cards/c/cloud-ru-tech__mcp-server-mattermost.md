# cloud-ru-tech/mcp-server-mattermost

⭐ 56 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/cloud-ru-tech/mcp-server-mattermost) · [官网](https://mcp-server-mattermost.readthedocs.io) · 组织维护

**让 Claude/Cursor 等 AI 助手读写 Mattermost 的 MCP 服务器**

基于 Python（3.10+）的 MCP 服务器，向 AI 助手暴露 39 个工具，覆盖 Mattermost 工作区的频道管理、消息收发与搜索、表情回应与线程、用户与团队查询、文件上传下载，以及需要付费版本的频道书签功能。支持 stdio 与 HTTP 两种传输模式，提供 static_token、client_token、oauth_proxy 三种认证方式，含默认团队 ID、超时重试、SSL 验证等配置项。通过 Docker 镜像或 PyPI 分发，文档站点提供 llms.txt 索引。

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

- 39 个工具覆盖频道、消息、回应、线程、用户、团队、文件
- stdio 与 HTTP 传输，三种认证模式（static_token/client_token/oauth_proxy）
- Mattermost OAuth 代理模式支持 Keycloak SSO 登录流程
- 提供 PyPI 包与 Docker 镜像，文档含 llms.txt

## 适用场景

- 让 AI 助手总结频道里的未读消息和线程讨论
- 通过对话在 Mattermost 频道发送、搜索、编辑消息
- 让 AI 助手上传报告文件并分享链接到指定频道

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L5: Let AI assistants read, search, and post in your Mattermost workspace
> L9: MCP Server

## 星数曲线

```mermaid
xychart-beta
    title "cloud-ru-tech/mcp-server-mattermost 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-18", "2026-12-25"]
    y-axis "stars" 53 --> 57
    line [54, 56, 56]
```

2026-11-26 54 → 2026-12-25 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `28ed8384f1f9` · [字段定义](../../DATASET.md)*
