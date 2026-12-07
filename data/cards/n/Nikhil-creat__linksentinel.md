# Nikhil-creat/linksentinel

⭐ 4 · HTML · 推送 2026-11-15 · [GitHub](https://github.com/Nikhil-creat/linksentinel) · [官网](https://linksentinel-frontend.vercel.app) · 个人维护

**AI 驱动的短链接服务 + RAG 对话式分析系统**

LinkSentinel 将短链接管理与基于 RAG 的分析端点结合：用户注册登录后通过 analytics/chat 端点以对话方式查询链接数据，底层依赖 pgvector 向量存储与 LLM 集成（Gemini/Groq，模型自动检测）。可观测性由 Prometheus 与 Grafana 提供，API 启动时自动创建数据表与 pgvector 扩展，迁移用 Alembic。部署路径为 Docker Compose 本地运行或 Render 免费层（附 render.yaml），前端为可部署到 Vercel/GitHub Pages 的静态多页站点。另含可选 CNN 恶意截图分类训练脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RAG 对话式链接分析端点（Bearer token 鉴权）
- Groq/Gemini 密钥自动检测模型
- pgvector 向量存储随 API 启动自动创建
- Prometheus/Grafana 内置监控（/metrics）

## 适用场景

- 自托管短链接服务并查看访问分析
- 用自然语言对话查询链接统计数据
- Render/Vercel 免费层快速部署带 AI 聊天面板的站点

## 场景标签

`RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L2: AI URL shortener + RAG analytics. Built by Nikhil Chary Sriramoju (github.com/Nikhil-creat).
> L10: Tables + pgvector extension are created on API startup. Register: POST /api/v1/auth/register, login at /api/v1/auth

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/linksentinel 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-07"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-07 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `3a8eb3b13465` · [字段定义](../../DATASET.md)*
