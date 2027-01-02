# webllm/renderify

⭐ 33 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/webllm/renderify) · [官网](https://webllm.github.io/renderify) · 组织维护

**给 LLM 对话/Agent 应用在浏览器直接渲染模型生成 UI 的运行时引擎**

Renderify 是 generative UI 的浏览器端渲染层：默认渲染经过校验与策略检查的 RuntimePlan JSON（支持状态、列表、表单、双向绑定、事件），计划不足以表达时在 opaque-origin 沙箱 iframe 中运行模型书写的 JSX/TSX，经 @babel/standalone 与 JSPM CDN 实现零构建、无部署步骤的运行时转译。提供 React 绑定、MCP Apps 适配器与 CLI/Playground。以 npm 包（TypeScript、MIT）分发。LLM 为可选，可仅作纯渲染运行时。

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

- 双通道渲染：经校验的声明式 RuntimePlan + 沙箱化 JSX/TSX 直跑浏览器
- 执行前策略检查（blocked tags、模块白名单、执行预算）与 strict/balanced/trusted/relaxed 四档安全配置
- 内置 OpenAI、Anthropic、Google、Ollama、LM Studio、Codex 的 LLM provider 包
- 10 个 hook 点与流式渲染管线（renderPromptStream）

## 适用场景

- 聊天/Agent 平台用模型输出动态渲染仪表盘、表单、卡片
- Agent 工具链根据用户数据生成可交互的操作界面而非纯文本
- 低代码后端由自然语言即时生成可运行 UI 组件
- 运行时生成上下文相关的动态表单与审批流

## 场景标签

 · 领域:LLM 基础设施/前端渲染

## 证据(README 行号)

> L23: Renderify is the rendering layer for generative UI. Return a RuntimePlan from a
> L26: validated and policy-checked before they render, and only the actions you allow
> L121: - **LLM chat / agent platforms** that need to render dynamic UI from model output (dashboards, forms, cards, data 
> L176: - LLM provider package (`@renderify/llm`) with built-in OpenAI, OpenAI Codex, Anthropic, Google, Ollama, and LM St

## 星数曲线

```mermaid
xychart-beta
    title "webllm/renderify 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-04 33 → 2027-01-02 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `15e2be84ea34` · [字段定义](../../DATASET.md)*
