# ihabkhaled/ClawAI

⭐ 26 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/ihabkhaled/ClawAI) · [官网](https://claw-ai.co) · 个人维护

**本地优先的多模型 AI 工作区：统一编排聊天、路由与文件生成**

一个可自托管的多模型 AI 控制平面：在一个工作区内接入 22 家模型提供方，按模态与上下文自动路由每个提示，覆盖聊天、语音/视频转录、网页研究爬取、PDF/Word/Excel/PowerPoint 生成、图像生成、模型对比实验室、公共文章生成与团队管理。以 Docker 微服务架构运行（24 个服务，含 RabbitMQ、Nginx、Prometheus/Grafana 可观测性），支持计量计费与按用量付费，本地推理通过 Ollama/llama.cpp 可选启用。尚未提供 SSO 与团队共享账单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个提供方接入与模态感知的 AUTO 路由，含共享熔断器
- 多模态输入：语音/视频转录、PDF/压缩包附件树、ClamAV 病毒扫描
- 编排实验室：2–5 模型对比评审及 9 种编排模式
- Ollama/llama.cpp 本地推理可选，GPU overlay 自动选择

## 适用场景

- 自托管一个统一入口使用多家大模型服务
- 团队场景下按角色分配计划并统计每人用量
- 让 AI 从聊天内容生成带引用的公开文章
- 在本地硬件上私有运行完整 AI 栈

## 场景标签

`聊天机器人` `模型网关` `图像生成` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L64: 10. **22 usable providers** — OpenAI, Anthropic, Gemini, DeepSeek, xAI, Ollama,
> L105: The installer checks prerequisites (Docker, Node.js 22+, Git), generates secrets,
> L186: ├── apps/

## 星数曲线

```mermaid
xychart-beta
    title "ihabkhaled/ClawAI 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 23 --> 27
    line [24, 26]
```

2026-11-26 24 → 2026-12-25 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7fd372837c6e` · [字段定义](../../DATASET.md)*
