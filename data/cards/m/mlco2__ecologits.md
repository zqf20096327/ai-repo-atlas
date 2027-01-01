# mlco2/ecologits

⭐ 374 · Python · MPL-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/mlco2/ecologits) · [官网](https://ecologits.ai/) · 组织维护

**为开发者估算生成式 AI API 调用能耗与环境足迹的 Python 库**

EcoLogits 以 Python 库形式提供，通过封装主流模型 API 的客户端调用来追踪能耗与环境影响估算。安装后可配合 openai、anthropic、cohere、google-genai、huggingface-hub、mistralai 等 provider 使用，按需以 extras 方式安装对应集成。项目隶属 Code Carbon 非营利组织，由志愿者维护并获赞助商支持；本地算力的碳核算被指引到姊妹项目 CodeCarbon。采用 MPL-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 API 调用追踪生成式 AI 的能耗与环境影响
- 支持 6 个 provider 的 pip extras 集成（openai/anthropic/cohere/google-genai/huggingface-hub/mistralai）
- 提供 Colab 入口、文档站与 Discord 社区
- 生态含 EcoLogits API、EcoLogits.js、Calculator 等配套工具

## 适用场景

- 为调用 LLM API 的应用加上能耗与碳排放估算
- 对比不同 provider 调用的环境足迹
- 本地算力场景改用 CodeCarbon 做碳核算

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: 🌱 **EcoLogits** tracks the energy consumption and environmental impacts of using generative AI models through APIs.
> L24: For integration with a specific provider, use `pip install ecologits[openai]`. We are currently supporting the foll

## 星数曲线

```mermaid
xychart-beta
    title "mlco2/ecologits 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 363 --> 375
    line [364, 365, 366, 368, 369, 371, 372, 373, 374, 374]
```

2026-12-03 364 → 2027-01-01 374（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `af828d27ab63` · [字段定义](../../DATASET.md)*
