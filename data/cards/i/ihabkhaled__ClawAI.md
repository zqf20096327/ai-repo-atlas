# ihabkhaled/ClawAI

⭐ 26 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/ihabkhaled/ClawAI) · [官网](https://claw-ai.co) · 个人维护

**本地优先的多模型 AI 工作区：路由、编排与团队管理**

自托管的 AI 控制平面，以微服务架构（约 26 个服务）运行，支持多模态聊天、文件生成、网页研究、模型比较与公共文章发布。接入 22 个模型提供方（OpenAI、Anthropic、Gemini、DeepSeek、xAI、Ollama、llama.cpp 及 OpenAI 兼容预设），按模态与上下文自动路由，内置熔断器与价格同步。提供团队管理、按量计费、可观测性与 13 种界面语言。安装依赖 Docker 与 Node.js 22+，本地模型为可选启用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个模型提供方接入与 AUTO 智能路由及共享熔断器
- 编排实验室：比较 2–5 个模型并含 9 种编排模式
- 本地优先：Ollama、llama.cpp 与本地图像模型可在自有硬件运行
- 多模态：语音、视频、转录、图像生成与 Typst 排版文件生成

## 适用场景

- 团队统一接入多家 LLM 并按用量计费管理
- 在自有硬件上私有化部署本地模型工作区
- 比较多个模型回答并由裁判排序
- 把对话转化为带引用的公开研究文章

## 场景标签

`LLM 可观测性` `图像生成` `多模态` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L64: 10. **22 usable providers** — OpenAI, Anthropic, Gemini, DeepSeek, xAI, Ollama,
> L67:  context-aware AUTO routing, and a shared provider circuit breaker.
> L126: stack — it stitches the split compose files and picks the right GPU overlay.

## 星数曲线

```mermaid
xychart-beta
    title "ihabkhaled/ClawAI 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-25", "2026-12-27"]
    y-axis "stars" 23 --> 27
    line [24, 26, 26]
```

2026-11-28 24 → 2026-12-27 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `747132bae759` · [字段定义](../../DATASET.md)*
