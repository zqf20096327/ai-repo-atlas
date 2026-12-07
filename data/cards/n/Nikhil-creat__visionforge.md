# Nikhil-creat/visionforge

⭐ 4 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Nikhil-creat/visionforge) · [官网](https://nikhil-creat.github.io/visionforge/) · 个人维护

**面向开发者的 AI 图像智能平台：诊断、代理规划与多模型共识**

FastAPI + Next.js 构建的图像智能平台：CNN 风格诊断、17 种图像操作、基于 LangGraph 的 plan→act→evaluate→self-heal 代理流程、Qdrant 向量检索的 RAG、Groq+Gemini 组成的多助手共识评审，并内置 prompt 注入防护、PII 脱敏、哈希链审计账本。Docker 一键启动，默认 CPU 运行，GPU 可选；提供 Prometheus 指标、Celery/Redis 任务队列与 PWA 前端。也定位为作品集项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 代理的 plan→act→evaluate→self-heal 流程
- Groq + Gemini 多助手评审共识机制
- prompt 注入防护、PII 脱敏、成本加权限流、哈希链审计
- 17 种图像操作与 PSNR/SSIM 评估

## 适用场景

- 搭建带安全防护与审计的图像 AI 服务
- 体验多 LLM 共识与代理式图像处理流程
- 本地 Docker 部署图像诊断与增强工具

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: A futuristic, catalogue-style AI image-intelligence platform and portfolio: CNN-style diagnostics, an agentic planne
> L9: |Backend|FastAPI, 17 image ops, agent plan→act→evaluate→self-heal, RAG, Celery/Redis, Prometheus metrics|
> L15: Quick start: `cp .env.example .env && docker compose up --build` → http://localhost:3000.

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/visionforge 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-07"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-07 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `021cc3d389b4` · [字段定义](../../DATASET.md)*
