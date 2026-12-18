# logicplanes/kaeso

⭐ 98 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/logicplanes/kaeso) · [官网](https://kaeso.app) · 个人维护 · 中文 README

**自托管 AI 网关：统一 API 接入多家模型并控预算**

用 Rust 编写的开源自托管 AI 网关（MIT，无付费版），将 50 家模型提供商汇聚为单一 API，应用保留原有 OpenAI/Anthropic/Gemini/ElevenLabs SDK 并由网关做协议转换，也支持本地运行时。核心控制面包括按组织/项目/成员/密钥的硬预算、回退与重试路由、密钥池、敏感信息掩码、SSO/SCIM 与审计日志、MCP portal、版本化评测。依赖 PostgreSQL、ClickHouse 与 Valkey，通过安装脚本或 Docker 部署到 Linux 服务器及多家云平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50 家提供商统一为一个 API，含本地 vLLM/Ollama/LM Studio/llama.cpp 转换
- 按组织/项目/成员/密钥的硬预算与回退、重试、加权分流、密钥池
- SSO、SCIM、角色与审计日志；MCP portal 面向 claude.ai、ChatGPT 等客户端
- KPMR 公开模型注册表：模型、价格与限额无需密钥即可读取

## 适用场景

- 为团队搭建统一的 LLM 接入入口并设预算上限
- 按成本或可用性在多家模型提供商间做回退与分流
- 自托管场景下记录调用成本与用量日志
- 向 claude.ai、ChatGPT 等客户端开放自建 MCP 服务器

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  The open-source AI gateway you run yourself
> L55: Apps keep their OpenAI, Anthropic, Gemini or ElevenLabs SDK, and Kaeso translates for each of the 50 providers and 
> L61:  Routes Fallbacks, retries, weighted splits and key pools

## 星数曲线

```mermaid
xychart-beta
    title "logicplanes/kaeso 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 13 --> 105
    line [20, 62, 65, 66, 68, 91, 92, 93, 98]
```

2026-11-25 20 → 2026-12-18 98（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8e526aec6f27` · [字段定义](../../DATASET.md)*
