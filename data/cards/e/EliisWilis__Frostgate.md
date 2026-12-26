# EliisWilis/Frostgate

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/EliisWilis/Frostgate) · 个人维护 · 中文 README

**给 AI 编码 agent 用的本地隐私网关，减少数据外泄**

以 FastAPI 实现的本地网关，仅绑定 127.0.0.1，将编码 agent 的请求路由到单一指定上游 provider。核心机制：.privacyignore 路径检查、密钥占位符替换、可选印尼手机号 PII 模式扫描、受限 shell 命令与 Markdown 链接出站检查、仅元数据的本地审计事件；上游 API key 保存在网关侧或 OS keyring。提供可选 Anthropic/Gemini 适配器（默认关闭）、只读 agent 模式、k-匿名化工具与离线演示。README 声明其是纵深防御而非沙箱或安全边界。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 请求/响应按可配置检查过滤：路径引用、密钥替换、出站命令模式检查
- 上游 provider key 与 agent 本地 bearer token 分离存放（keyring/环境变量）
- 内置 OpenAI/OpenRouter/Groq/Google/Cerebras/Ollama/LiteLLM 等 Chat Completions 目标
- 提供只读 agent 模式（read_file/list_dir/search_text）与离线合成演示

## 适用场景

- 本地运行编码 agent 时减少密钥与敏感文件被意外发送到上游
- 为团队统一管理上游 provider key 并保留元数据审计事件
- 用 .privacyignore 与占位符策略约束 agent 发出的项目内容

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: Frostgate is an early-stage local gateway for AI coding agents, designed to help reduce accidental user-data exposu
> L78: Built-in Chat Completions destinations are **OpenAI, OpenRouter, Groq, Google, Cerebras, loopback-only Ollama, and 

## 星数曲线

```mermaid
xychart-beta
    title "EliisWilis/Frostgate 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cc8d7effb1d6` · [字段定义](../../DATASET.md)*
