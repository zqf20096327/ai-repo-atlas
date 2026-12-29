# ReNothingg/ReMind

⭐ 17 · Python · NOASSERTION · 推送 2026-11-25 · [GitHub](https://github.com/ReNothingg/ReMind) · [官网](https://chat.synvexai.com) · 个人维护

**面向终端用户的 AI 聊天平台：流式对话、多模态与工具执行**

以产品化底座形式组织的 AI 应用：React/Vite 前端加 Flask 后端，提供 SSE 流式聊天、会话管理与只读分享链接、Google OAuth 与 Telegram OIDC 登录、文件上传、翻译与语音合成端点，以及数据导出/删除等隐私流程。AI 部分通过 provider 适配器接入，内置 echo 与 demo_image 供本地冒烟测试；聊天工具运行时支持文件读写、Canvas 点编辑、网页检索、CSV 表格分析与 GitHub 读取，限 16 轮工具、每轮 4 次调用。Telegram 机器人作为同步渠道。部署走 Docker Compose（Nginx/PostgreSQL/Redis/Celery）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSE 流式聊天与会话管理，支持 guest/auth 双模式与只读分享链接
- 聊天工具运行时：文件分页读取、Canvas 点编辑、网页研究、CSV 分析、GitHub 限定路径读取
- 工具执行限额：16 轮、每轮 4 次调用、32 次操作、180 秒后不再启动新工具
- Google OAuth/Telegram OIDC 登录，隐私端点支持数据导出与删除

## 适用场景

- 自托管一个带会话历史和分享链接的 AI 聊天工作台
- 通过 Telegram 机器人使用同步的聊天通道
- 让聊天中的工具完成文件比对、表格聚合与网页检索任务

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L30: **ReMind** это AI-приложение на React/Vite и Flask, собранное как продуктовая база: streaming chat, сохранение сесс
> L42: - Streaming AI chat через `POST /chat` с server-sent events.

## 星数曲线

```mermaid
xychart-beta
    title "ReNothingg/ReMind 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-30 17 → 2026-12-29 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `10acca8713dc` · [字段定义](../../DATASET.md)*
