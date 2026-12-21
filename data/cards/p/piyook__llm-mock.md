# piyook/llm-mock

⭐ 26 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/piyook/llm-mock) · [官网](https://www.npmjs.com/package/llmock) · 个人维护

**本地模拟 LLM API 的开发测试服务器，免 API 费用**

基于 Fastify 的本地服务器，模拟 OpenAI、Anthropic 与 Gemini 三类 API，供开发与测试时将 SDK 指向它替代真实接口。提供响应规则返回自定义文本/JSON、Claude 工具调用模拟、SSE 流式、mock embeddings、真实调用录制后离线回放、chaos 模式注入 429/500 等错误以及中途断流，并带实时 dashboard 与请求日志。需 Node.js 24+，可经 npm 安装或 Docker 运行，无鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 OpenAI/Anthropic/Gemini API 及任意 OpenAI 风格接口
- 录制真实回复为 fixture 后离线回放
- chaos 模式模拟错误、限流与断流以测试重试逻辑
- 实时 dashboard 与请求日志

## 适用场景

- 无 API 成本地快速原型
- 测试 agent 工具调用循环

## 场景标签

 · 领域:开发测试工具/LLM 基础设施

## 证据(README 行号)

> L8: A lightweight local server that simulates LLM APIs for development and testing. Point your OpenAI, Anthropic or Gemi
> L17: - **Simple and lightweight**: easier to set up than a local model and uses far fewer system resources
> L50: To add LLMock to an existing project (`npm install llmock`) or run it in Docker, see Installation.

## 星数曲线

```mermaid
xychart-beta
    title "piyook/llm-mock 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-22 26 → 2026-12-21 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dba2ba99b5af` · [字段定义](../../DATASET.md)*
