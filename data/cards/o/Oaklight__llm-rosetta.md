# Oaklight/llm-rosetta

⭐ 107 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Oaklight/llm-rosetta) · [官网](https://llm-rosetta.readthedocs.io) · 个人维护 · 中文 README

**自托管 LLM API 网关与格式转换库：多格式双向互转**

以中心中间表示（IR）实现 OpenAI、Anthropic、Google 等 API 线格式的双向转换，可作为 Python 库使用（转换器/管道/工具箱三级入口），也可运行自托管网关，为 Claude Code、Codex CLI、Aider 等 OpenAI 兼容客户端做后端。网关保留用户自己的上游凭证与路由配置，不含托管聚合服务；Python 3.11+ 核心零第三方依赖，转换可能损失信息并以警告形式报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hub-and-spoke IR：任意支持格式间双向转换，含流式 chunk
- 自托管网关：按模型名路由、密钥轮换、限流、日志与用量报告
- Python 3.11+ 核心零第三方运行时依赖
- 内置管理控制台管理 providers、模型、API key 与可观测性数据

## 适用场景

- 让使用不同 API 方言的客户端共用自有的模型上游
- 会话中途切换模型供应商时转换已有对话记录
- 在不持有各厂商账号的情况下自建多格式网关
- 以 IR 形式保存历史与编排状态，调用时再渲染为特定方言

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L23: Representation (IR). Use it as a Python library, or run the self-hosted gateway
> L100: |**Entry point**|`tool_ops`, `transforms`, `capabilities`|`ChatCompletionsConverter()`|`convert()` / `ConversionPi
> L171: provider under `models`. The gateway routes by model name and converts between

## 星数曲线

```mermaid
xychart-beta
    title "Oaklight/llm-rosetta 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 99 --> 108
    line [103, 102, 101, 102, 100, 101, 102, 105, 106, 107, 107]
```

2026-11-24 103 → 2026-12-23 107（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ed8f30f55e85` · [字段定义](../../DATASET.md)*
