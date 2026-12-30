# liamsmith86/talaria-webui

⭐ 13 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/liamsmith86/talaria-webui) · [官网](https://fly.withtalaria.com/) · 个人维护

**自托管的 Hermes Agent 网页聊天界面**

Talaria WebUI 是一个轻量级 Web 应用，通过 Hermes Agent 的 API 服务器功能与已部署的 agent 远程连接，安装时需填入 API key，不要求与 agent 同机部署。界面提供流式回复（含推理与工具活动展示）、Markdown 与代码高亮、图片/文本附件、会话搜索/分支/重命名、消息编辑与重生成、token 计数、Hermes 配置切换等。可选在 Hermes Agent 侧安装 Talaria 插件以扩展 API 返回信息；部分功能依赖该插件。支持脚本、Docker、源码构建三种安装方式，MIT 许可，支持 12 种界面语言。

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

- 通过 Hermes Agent API 远程连接，可部署在不同服务器
- 流式回复展示推理过程与工具活动，支持运行中插话引导
- 可选 Hermes 插件扩展 API 能力与界面信息量
- 12 种界面语言、移动/桌面双布局、亮暗主题

## 适用场景

- 为已部署的 Hermes Agent 配一个自托管网页聊天入口
- 在手机浏览器上远程访问和管理 agent 会话
- 查看 agent 回复的推理、工具调用与 token 用量细节

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L16: Talaria WebUI is a lightweight, performant, and secure application for chatting with your Hermes Agent. The core de
> L18: Talaria WebUI uses Hermes Agent's API server feature to interface with your agent and upon installation you will be

## 星数曲线

```mermaid
xychart-beta
    title "liamsmith86/talaria-webui 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-22", "2026-12-30"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-01 11 → 2026-12-30 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `137ac50e7c17` · [字段定义](../../DATASET.md)*
