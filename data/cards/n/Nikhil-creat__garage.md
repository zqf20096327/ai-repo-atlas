# Nikhil-creat/garage

⭐ 4 · HTML · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Nikhil-creat/garage) · [官网](https://garage-backend-mauve.vercel.app) · 个人维护

**浏览器 3D 驾驶模拟游戏，接入 AI 教练与视觉扫描**

基于 Three.js 的浏览器 3D 驾驶模拟游戏，提供实时天气数据接入与 AI 后端。后端为 FastAPI，暴露 /api/agent（Agent 教练）、/api/cnn（Sobel CNN 场景扫描）、/api/health 端点，RAG 采用 TF-IDF 实现，LLM 走 Groq 且为可选。支持 Docker Compose 一键起全栈，也可仅静态部署（教练离线回退）；提供 PWA 与通过 GitHub Actions 构建的 Android APK；排行榜可选接 Supabase。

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

- Agent 教练、TF-IDF RAG 与 Sobel CNN 扫描端点
- Docker Compose 全栈部署或纯静态部署两种方式
- PWA 支持，GitHub Actions 产出 Android APK
- 实时天气/车辆数据源（Open-Meteo、NHTSA vPIC）

## 适用场景

- 在浏览器里玩带实时天气的 3D 驾驶模拟
- 部署 FastAPI 后端提供 Agent 教练与场景扫描 API
- 构建 Android 版驾驶游戏安装包

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L2: 3D driving sim + AI backend. Built by Nikhil Chary Sriramoju.
> L6: - Agent + RAG + CNN endpoints: `/api/agent`, `/api/cnn`, `/api/health`.
> L17:   P[Browser / PWA / Android app] -->|HTTPS| R[FastAPI + static site on Render]

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/garage 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-06"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-06 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `b69494485fe7` · [字段定义](../../DATASET.md)*
