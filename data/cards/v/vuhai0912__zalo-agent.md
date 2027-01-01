# vuhai0912/zalo-agent

⭐ 21 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/vuhai0912/zalo-agent) · 个人维护

**自托管的常驻 Zalo 账号 AI 助手：多账号+17 工具+记忆**

以 Node/TypeScript 编写、SQLite 存储的自托管 agent，常驻于两类 Zalo 通道：个人账号（经 zca-js，含封号风险提示）与官方 Zalo Bot 账号。单进程运行多账号，每账号配独立 persona、模型与工具集；提供 17 个内置工具（搜索、语音转写、画图、文档生成、定时任务等）并支持外接 MCP server（仅 HTTP，默认关闭）。内置 Hono+React 仪表盘，提供 70 项热更新参数、会话回看与调用 trace。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两类 Zalo 通道并存：个人账号（zca-js，富文本/文件/表情）与官方 Bot 账号
- 17 个内置工具按账号开关，另可挂载外部 MCP server（default-deny）
- Web 仪表盘：多账号管理、QR 登录、70 项热更新参数、逐步 trace
- SQLite 会话历史 + rolling summary + save_memory 长期记忆

## 适用场景

- 在 Zalo 上跑一个可查知识库、记事的个人助理
- 让 agent 定时主动发提醒或报告到指定会话
- 为小团队挂载公司政策/FAQ 文档供 agent 检索回答

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Agent AI thường trú trên Zalo. Chạy được trên hai loại kênh : tài khoản Zalo cá nhân (qua zca-js)
> L22: Luồng một lượt: **tin Zalo -> lọc (allowlist, @mention) -> gộp theo thread -> agent loop (LLM tự
> L187: Hono + React + Tailwind, phục vụ ngay từ chính tiến trình agent tại `http://127.0.0.1:3900`.

## 星数曲线

```mermaid
xychart-beta
    title "vuhai0912/zalo-agent 星数(近 2 点)"
    x-axis ["2026-12-25", "2027-01-01"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-25 21 → 2027-01-01 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a6d19ea86f7a` · [字段定义](../../DATASET.md)*
