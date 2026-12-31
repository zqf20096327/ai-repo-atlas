# damiansire/genai-fullstack-blueprint

⭐ 92 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/damiansire/genai-fullstack-blueprint) · 个人维护

**多模态 GenAI 全栈参考架构：Angular + Node/Express AI 网关**

TypeScript monorepo 形式的脚手架项目（README 自述为构建参考而非成品），前端 Angular standalone 组件架构，后端 Node.js/Express 分层 API 网关，接入 Google Gemini 与 OpenAI 插件实现文本生成、图像生成、流式输出、工具调用驱动的服务端 UI 渲染、RCI 迭代精炼与 token 用量追踪。内置认证、限流、prompt 注入启发式检查等网关防护模式；含 228 个后端测试与 99 个前端测试的 CI 验证，以及 Docker Compose 冒烟脚本。RAG 摄取为 501 存根，Image OCR 为模拟实现。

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

- 统一 IModelStrategy 插件端口的多模型路由与断路器自动降级链（OpenAI、本地 SLM 槽位）
- Express AI 网关内置 auth→限流→token 限额→安全检查链与 SSE 流式传输
- 基于 LLM Tool Calls 的服务端驱动 Generative UI（@defer 动态渲染）
- CI 全链路验证：228 后端测试、99 前端测试、Docker Compose 冒烟脚本

## 适用场景

- 搭建多模态 AI 应用的全栈起点脚手架
- 学习 AI 网关的认证、限流、降级与安全防护模式
- 搭建支持文本/图像生成的企业级 B2B SaaS AI 平台原型
- 参考 TypeScript monorepo 前后端解耦的工程实践

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L1: # 🚀 Full-Stack Multimodal AI Application: A Reference Blueprint
> L5: This repository is a **reference blueprint** (a scaffold to build on, not a turnkey product) for modern, scalable we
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ece0d31dfb3a` · [字段定义](../../DATASET.md)*
