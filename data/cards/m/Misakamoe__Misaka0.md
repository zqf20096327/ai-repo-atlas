# Misakamoe/Misaka0

⭐ 24 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Misakamoe/Misaka0) · [官网](https://t.me/Misaka0_bot) · 组织维护 · 中文 README

**自带 AI Agent 与 WebUI 管理后台的轻量 Telegram 机器人**

单进程部署的 Telegram Bot，内置 AI Agent 与同源 Web 管理后台（支持 Telegram Mini App 与浏览器 OIDC 登录）。AI 部分支持 OpenAI/Anthropic/Gemini 协议与自定义中转、联网搜索、STT/TTS、远程 Linux 沙箱、Skills 与 MCP 客户端/服务端。另有 13 个原生模块（RSS、天气、汇率、贴纸转换、群管理、以图搜图、邮件收件箱等）。官方 Docker 镜像以非 root 只读文件系统运行，常态内存约 100–130 MiB；也可用 Node.js 24 从源码部署。界面支持四种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多协议 AI 接入：OpenAI / Anthropic / Gemini 及自定义 HTTPS 中转站
- 内置 MCP Server（/mcp）与外部 MCP 客户端（HTTP / SSE / stdio）
- 13 个原生模块：RSS、天气、汇率、贴纸转换、群管理、以图搜图等
- WebUI 图形化 AI 配置与口令加密全量备份

## 适用场景

- 在 Telegram 私聊与群聊中直接与 AI 对话并调用生图、语音等能力
- 用 RSS、天气、提醒、群管理等模块搭建个人/群组助手
- 通过 MCP Server 对外暴露机器人能力供其他客户端调用
- 部署后经 WebUI 或 Telegram Mini App 远程管理配置

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: 轻量、单进程的 Telegram Bot 与内置 AI Agent，自带同源 Web 管理后台（支持 Telegram Mini App 与浏览器 OIDC 登录）。
> L17: - **原生模块与扩展**：内置 13 个模块（RSS、天气、汇率、贴纸转换、订阅转换、替身联系、群管理、GitHub 说说、命令别名、定时提醒、Emby、以图搜图、自建域收件箱）；支持 Fly Sprites / InstaBo
> L126: ### 13 个原生模块

## 星数曲线

```mermaid
xychart-beta
    title "Misakamoe/Misaka0 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-31"]
    y-axis "stars" 21 --> 25
    line [22, 24, 24]
```

2026-12-25 22 → 2026-12-31 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7b9395837b31` · [字段定义](../../DATASET.md)*
