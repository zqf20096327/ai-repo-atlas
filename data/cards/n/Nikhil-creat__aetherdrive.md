# Nikhil-creat/aetherdrive

⭐ 4 · HTML · 推送 2026-11-15 · [GitHub](https://github.com/Nikhil-creat/aetherdrive) · [官网](https://nikhil-creat.github.io/aetherdrive/) · 个人维护

**AI-native 云工作区示例：带引用回答的 agentic RAG 协作助手**

AetherDrive 是一个云工作区展示项目，包含 Vercel serverless 形式的 Copilot 聊天接口（/api/chat），以及可本地 Docker 运行的完整平台：FastAPI + Celery + MinIO 组成的文件上传、混合 pgvector 搜索与 /copilot 流程；v3 加入 Guard（prompt-injection 防护与密钥脱敏）、带来源的浏览器内 RAG、语音输入与命令面板，并提供 npm run eval 评测脚本输出结果到 evals/RESULTS.md。由 Nikhil Chary Sriramoju 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Vercel serverless Copilot（/api/chat），模型按环境变量自动检测
- 完整平台栈：FastAPI + Celery + MinIO + pgvector 混合搜索
- Guard 模块：prompt-injection 防护与 secret 脱敏，附 eval 脚本
- 带来源引用的浏览器内 RAG 与语音输入

## 适用场景

- 搭建带引用出处的文件问答工作区
- 参考其 RAG + 对象存储 + 搜索的架构组织自己的云平台
- 对 prompt-injection 防护和密钥脱敏运行评测

## 场景标签

`模型评测` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L2: Static showcase + Vercel serverless Copilot (/api/chat).
> L3: Env vars (Vercel > Settings > Environment Variables): GROQ_API_KEY and/or GEMINI_API_KEY. Model auto-detected.
> L10: Flow: register -> login -> POST /files/presign -> PUT to MinIO -> POST /files/{id}/complete -> /search, /copilot

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/aetherdrive 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-10"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-10 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `9decd2a44ac5` · [字段定义](../../DATASET.md)*
