# inference-gateway/adl-cli

⭐ 16 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/inference-gateway/adl-cli) · [官网](https://github.com/inference-gateway) · 组织维护

**从 ADL YAML 文件生成与管理 A2A 协议 AI Agent 项目的 CLI 脚手架**

Go 编写的命令行工具，读取 YAML 格式的 Agent Definition Language 文件，生成基于 A2A（Agent-to-Agent）协议的完整项目脚手架，支持 Go/Rust/TypeScript 三种语言。提供 init 交互式向导、generate 代码生成、validate schema 校验三个命令；生成的项目含认证、审计日志、OpenTelemetry 遥测、CI/CD 工作流（GitHub Actions + semantic-release）、DevContainer/Flox 沙箱环境，并可配置 Kubernetes/Cloud Run/Vercel/Cloudflare 部署。声明处于早期开发阶段，生产使用需谨慎。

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

- 从 YAML ADL 文件生成完整项目脚手架，支持 Go/Rust/TypeScript
- 内置 ADL schema 校验与 .adl-ignore 实现保护
- 生成 GitHub Actions CI/CD 流水线与 semantic-release 发布配置
- 多 AI 提供商配置与 OpenTelemetry 遥测、MCP 客户端接入

## 适用场景

- 为企业内部快速初始化符合 A2A 协议的 agent 项目
- 统一团队 agent 项目的代码结构与工程规范
- 从声明式清单生成 CI/CD 与部署配置

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L17: The ADL CLI helps you build enterprise-ready A2A agents quickly by generating complete project scaffolding from YAM
> L33: - 🤖 **Multi-Provider AI** - OpenAI, Anthropic, Google, Groq, Mistral, DeepSeek, Cohere, Cloudflare, Moonshot, Ollam

## 星数曲线

```mermaid
xychart-beta
    title "inference-gateway/adl-cli 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `5c5555461778` · [字段定义](../../DATASET.md)*
