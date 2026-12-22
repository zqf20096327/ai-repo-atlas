# palileo/llm-finetuning

⭐ 16 · 推送 2026-12-16 · [GitHub](https://github.com/palileo/llm-finetuning) · 个人维护

**向开发者提供去审查 LLM 推理的 API 服务**

Abitmodels 是一个通过 API 提供去审查（abliterated）LLM 推理访问的服务。其模型在权重层面移除了拒绝行为，输出在不同 prompt 与会话间保持一致。提供标准 chat-completions 请求/响应格式，现有 OpenAI 客户端代码仅需修改 base URL 与 API key 即可接入；附带用量仪表盘与按 key 的速率限制。README 声明该仓库为自动生成，模型可用性与定价见官网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- API 提供多个 abliterated 模型家族的访问
- chat-completions 标准格式，OpenAI 客户端改 base URL 即可接入
- 用量仪表盘与 per-key 速率限制
- 拒绝行为在权重层面移除，无需越狱 prompt

## 适用场景

- 接入无需内容过滤的 LLM 推理 API
- 用现有 OpenAI 客户端代码直接调用去审查模型
- 按 API key 管理用量与速率限制

## 场景标签

 · 领域:LLM 基础设施/API 服务

## 证据(README 行号)

> L5: Abitmodels provides access to uncensored, abliterated LLMs for unrestricted inference.
> L25: The API follows the familiar chat-completions shape, so most existing OpenAI-client code only
> L30: Auto-generated repository. See the website for live model availability and pricing.

## 星数曲线

```mermaid
xychart-beta
    title "palileo/llm-finetuning 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 7 --> 17
    line [8, 16, 16]
```

2026-12-18 8 → 2026-12-22 16（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c273b8e611aa` · [字段定义](../../DATASET.md)*
