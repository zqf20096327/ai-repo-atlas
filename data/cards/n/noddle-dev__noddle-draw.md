# noddle-dev/noddle-draw

⭐ 20 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/noddle-dev/noddle-draw) · [官网](https://draw.noddle.dev) · 组织维护

**免登录在线协作图表白板，AI 协同编辑（自带 API key）**

开源匿名图表协作白板：分享链接即获编辑权，无账号，浏览器内自动生成身份。功能含 47 种图形与云厂商模板、A* 自动路由连接线、实时光标同步与评论线程、版本历史、多页演示模式，以及导入导出 SVG/PNG/Mermaid/draw.io。AI 部分通过 BYOK（key 存于浏览器 localStorage）实现对话式编辑、白板照片转可编辑图形、文本/Mermaid 转图，另提供 stdlib MCP 服务器供 AI agent 经 REST API 编辑画板。自托管需 Docker（FastAPI + React + Postgres，无 DATABASE_URL 时退化为文件存储）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 匿名链接即权限的实时协作（WebSocket 同步、评论、版本历史）
- AI co-editor：对话编辑、白板照片转图形、Mermaid 转图，key 仅存浏览器
- 内置 stdlib MCP 服务器，agent 可经 REST API 操作画板
- 导出 SVG/PNG/GIF/Mermaid，可导入 draw.io 与 SVG

## 适用场景

- 团队无需注册即可共享链接协作画架构图
- 拍照白板一键转成可编辑图形
- 让 AI agent 通过 MCP 生成和修改画板

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: **Open-source anonymous diagram board** — structured shapes and smart
> L11: Excalidraw, plus an AI co-editor that edits the board with you (bring your
> L118: - 🧩 **Agent-friendly** — a stdlib MCP server (boards as

## 星数曲线

```mermaid
xychart-beta
    title "noddle-dev/noddle-draw 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-27", "2027-01-01"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-03 19 → 2027-01-01 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `e48f387a2b1c` · [字段定义](../../DATASET.md)*
