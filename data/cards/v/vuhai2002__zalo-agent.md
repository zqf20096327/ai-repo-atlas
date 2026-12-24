# vuhai2002/zalo-agent

⭐ 21 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/vuhai2002/zalo-agent) · 个人维护

**自托管的 Zalo 内 AI 助手：多账号、多工具、网页仪表盘**

常驻 Zalo 的自托管 AI agent，支持个人账号（zca-js，非官方）与 Zalo Bot 官方账号两种通道，多账号共存于单进程且各有独立 persona、模型与工具配置。内置 17 个工具（联网检索、语音转录、图像生成/编辑、Word/Excel 生成、定时任务等），支持外接 MCP server（默认关闭、按 agent 授权）、SQLite 知识库检索（FTS5+bm25+RRF）、持久记忆与滚动摘要。LLM 端不绑定供应商，接受任意 OpenAI 兼容端点或 Anthropic。附带 Hono+React 仪表盘，含 70 个可热改参数与逐轮调用 Trace。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单进程多账号，每账号独立 persona/模型/工具/知识源，权限取交集
- 17 个内置工具 + 外接 MCP server（HTTP 传输，默认拒绝，带 tool 指纹漂移复审核机制）
- 个人通道将模型 Markdown 翻译为 Zalo 原生 textProperties 格式（粗体/四色文字/emoji）
- SQLite 记忆体系：按线程历史、rolling summary、token 预算控制

## 适用场景

- 在 Zalo 个人号或 Bot 上部署一个可联网、可定时的私人助手
- 为客服/群组机器人加载企业文档做知识库问答
- 接入外部 MCP 工具服务器并按 agent 粒度授权
- 多账号统一在一个 Web 仪表盘里管理会话、记忆与日志

## 场景标签

`AI 助手` `聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: Agent AI thường trú trên Zalo. Chạy được trên hai loại kênh : tài khoản Zalo cá nhân (qua zca-js)
> L82: 17 công cụ, bật/tắt từng cái theo account ngay trên dashboard.
> L187: Hono + React + Tailwind, phục vụ ngay từ chính tiến trình agent tại `http://127.0.0.1:3900`.

## 星数曲线

```mermaid
xychart-beta
    title "vuhai2002/zalo-agent 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-21", "2026-12-24"]
    y-axis "stars" 16 --> 22
    line [17, 18, 19, 20, 21, 21]
```

2026-11-25 17 → 2026-12-24 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `94a9feeb52f8` · [字段定义](../../DATASET.md)*
