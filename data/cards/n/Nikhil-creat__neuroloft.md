# Nikhil-creat/neuroloft

⭐ 4 · HTML · 推送 2026-12-02 · [GitHub](https://github.com/Nikhil-creat/neuroloft) · [官网](https://neuroloft.23641a05k6.workers.dev/) · 个人维护

**给独立工作者提供带 AI 助手的氛围工作空间**

离线优先的浏览器端氛围工作空间：提供程序化雨声/咖啡馆/双耳节拍音频、实时展示的 5-4-4-5 神经网络与反向传播、4-agent swarm、本地 TF-IDF RAG 引用检索、番茄钟与 AI Director 聊天。前端为纯静态站点可零后端运行；Cloudflare Pages Functions 后端实现 Groq→Gemini 故障转移与自动模型发现；另提供 docker-compose 部署的 FastAPI 后端，含 /api/chat、/ws 等端点与 20 请求/分钟限流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 前端纯静态可零后端、$0 成本运行
- 多 provider 路由：Groq→Gemini→Claude 故障转移，模型自动发现
- 内置 TF-IDF 本地 RAG，回答带引用
- Luna 助手支持离线内置脑模式并在 localStorage 记住用户

## 适用场景

- 专注工作时播放程序化氛围音并配合番茄钟
- 部署后通过浏览器访问多模型 AI 聊天与 RAG 问答
- 自托管 FastAPI 后端运行完整功能

## 场景标签

`多智能体` `AI 助手` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L4: Offline-first AI workspace: procedural rain/café/binaural audio, live 5-4-4-5 neural net with backprop, 4-agent swar
> L8: - `functions/api/` Cloudflare Pages Functions backend (`/api/chat`, `/api/models`): Groq then Gemini failover, auto 

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/neuroloft 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-08 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `4382db78ff88` · [字段定义](../../DATASET.md)*
