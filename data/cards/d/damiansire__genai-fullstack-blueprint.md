# damiansire/genai-fullstack-blueprint

⭐ 92 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/damiansire/genai-fullstack-blueprint) · 个人维护

**多模态 GenAI 全栈参考架构：Angular 客户端 + Node.js AI 网关**

TypeScript monorepo 形式的脚手架项目，供开发者在其上构建多模态生成式 AI 应用：前端为 Angular Standalone Components，后端为 Express 分层 API 网关，通过插件机制接入 Google Gemini 与 OpenAI 模型，内置断路器与备用模型链（含本地 SLM 槽位）、SSE 流式输出、令牌用量跟踪、提示注入启发式检查与速率限制。README 明确其非交钥匙产品，RAG 与 OCR 为未实现或模拟状态，CI 验证 239 项后端与 100 项前端测试及 Docker 栈健康检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 IModelStrategy 插件端口接入 Gemini 与 OpenAI，断路器打开时按 FALLBACK_MODEL_CHAIN 自动降级
- 服务器驱动 Generative UI：基于 LLM Tool Calls 动态渲染组件
- CI 每次推送验证类型检查、339 项测试、生产构建与 Docker Compose 栈端到端冒烟
- 网关含 auth→rate-limit→token-limit→safety→handler 的分层防护链

## 适用场景

- 作为起点搭建自己的多模态 AI SaaS 平台
- 参考其 AI 网关的鉴权、限流与模型降级模式
- 学习 Angular + Express 的 TypeScript 全栈工程实践

## 场景标签

 · 领域:全栈开发/LLM 基础设施

## 证据(README 行号)

> L5: This repository is a **reference blueprint** (a scaffold to build on, not a turnkey product) for modern, scalable we
> L131: This platform includes three AI features behind the same gateway. One of them, Image OCR, is simulated today:
> L135: - Routing across the plugins that ship today: three **Google** model plugins (`gemini-text-gen`, on Gemini 3.5 Fla

## 星数曲线

```mermaid
xychart-beta
    title "damiansire/genai-fullstack-blueprint 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 91 --> 93
    line [92, 92]
```

2026-12-02 92 → 2026-12-31 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `df523f65e7a8` · [字段定义](../../DATASET.md)*
