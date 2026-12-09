# webllm/renderify

⭐ 33 · TypeScript · MIT · 推送 2026-11-17 · [GitHub](https://github.com/webllm/renderify) · [官网](https://webllm.github.io/renderify) · 个人维护

**给 LLM/Agent 应用渲染模型生成 UI 的浏览器运行时**

Renderify 是 generative UI 的浏览器端渲染层：接收 RuntimePlan JSON 或模型生成的 JSX/TSX 源码，经校验与安全策略检查后在浏览器渲染，无需构建服务器或部署步骤。默认通道渲染纯声明式计划（支持列表、条件、表单双向绑定、状态流转，无代码执行）；开放通道在 opaque-origin sandbox iframe 中经 @babel/standalone 与 JSPM 运行模型源码。可与 Vercel AI SDK、AG-UI、MCP Apps 等框架配合，LLM 为可选（可仅作渲染器）。npm 分发，含 React 绑定与 CLI playground。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双通道渲染：校验过的 RuntimePlan 默认通道 + sandbox iframe 运行模型 JSX/TSX
- 零构建：源码经 @babel/standalone + JSPM CDN 在浏览器直接转译执行
- 安全策略：四种 profile（strict/balanced/trusted/relaxed）、模块白名单、执行预算与动作 allowlist
- 内置 OpenAI、Anthropic、Google、Ollama、LM Studio、Codex 提供商适配（@renderify/llm）

## 适用场景

- 聊天/Agent 平台把模型输出渲染成仪表盘、表单、卡片
- Agent 分析数据后动态生成交互式操作界面而非纯文本
- 低代码场景下用户自然语言描述即生成可运行 UI 组件
- 运行时生成上下文感知的动态表单与审批流

## 场景标签

 · 领域:前端/LLM 应用开发工具

## 证据(README 行号)

> L23: Renderify is the rendering layer for generative UI. Return a RuntimePlan from a
> L54: Agent frameworks and protocols decide how UI travels between a model, your
> L116: - **LLM is optional**: You can use Renderify as a renderer-only runtime by supplying RuntimePlan/source from your 

## 星数曲线

```mermaid
xychart-beta
    title "webllm/renderify 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-10 33 → 2026-12-09 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `87689a4d2229` · [字段定义](../../DATASET.md)*
