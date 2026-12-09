# Nikhil-creat/kv-freight

⭐ 4 · JavaScript · MIT · 推送 2026-11-02 · [GitHub](https://github.com/Nikhil-creat/kv-freight) · [官网](https://nikhil-freight-site-4z6d8etzv-nikhil-creats-projects.vercel.app/) · 个人维护

**物流品牌展示站：滚动视频主页+RAG 问答与 CNN 演示**

虚构货运品牌的单页展示站，同时作为作者的全栈 AI 作品集：包含滚动驱动的视频 hero、服务条目、凭证与项目板块、联系表单。AI 部分由规划器+工具（报价、追踪）或浏览器内 TF-IDF RAG 组成，LLM 回答经 Vercel serverless /api/chat 代理 Groq/Gemini，密钥留在服务端，无密钥时回退到本地 RAG。另有浏览器内运行的未训练 CNN 演示、CSP 安全策略、限流与注入防护、Docker 部署与 CI 测试。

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

- agentic copilot：planner→工具调用或 TF-IDF RAG 回答
- serverless 代理 Groq/Gemini，多模型自动检测与自动 failover
- 浏览器内 CNN 演示（conv→ReLU→maxpool→dense，未训练）
- Docker 构建、GitHub Actions CI、PWA manifest 与安全策略

## 适用场景

- 作为货运/物流类企业展示站模板
- 展示前后端+LLM 代理的全栈作品集
- 学习 RAG copilot 与多模型 failover 的实现方式

## 场景标签

`RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L2: **What this project is:** a fictional-brand freight company showcase that doubles as Nikhil Chary Sriramoju's full-s
> L19: - Copilot: planner → tools (quote, track) or TF-IDF RAG over a built-in knowledge base; LLM answers come from the s
> L47: Browser (static hero, RAG copilot, board) -> `/api/chat` -> `api/_llm.js` -> Groq (models auto-detected via `/model

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/kv-freight 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-09"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-09 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `3676c2327734` · [字段定义](../../DATASET.md)*
