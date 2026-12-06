# GrantonM/loghound

⭐ 14 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/GrantonM/loghound) · 个人维护

**AI 日志诊断引擎：分析日志定位根因并给出修复建议**

面向开发者、SRE 和 DevOps 工程师的日志诊断引擎。用户粘贴应用、数据库、容器或服务器原始日志（可附带本地代码文件），引擎自动脱敏密钥与 PII、定位失败的具体文件与行号、构建按时间排列的事件时间线，并生成带证据依据的修复步骤。提供 React+Express 全栈 Web 应用与独立的 Python Streamlit 仪表盘两种形态；支持多家云端 API 与 Ollama/LM Studio 等本地模型，无 API key 时可用离线启发式模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持任意 API key 的云端提供商及零 key 本地模型（Ollama/LM Studio/OpenAI 兼容端点）
- 浏览器端自动脱敏邮箱、IP、数据库密码、Bearer token 等
- 定位失败的具体文件路径、行号、函数与运行时上下文
- 拖拽源码文件作为上下文，生成行级修复建议并导出 Markdown 报告

## 适用场景

- 服务器报错时粘贴日志快速定位根因
- 结合本地代码库获得行级修复建议
- 离线环境下用本地模型分析日志保护隐私
- 导出事件报告用于工单或复盘

## 场景标签

 · 领域:开发者工具/可观测性

## 证据(README 行号)

> L9: LogHound is an AI-powered log diagnostics engine for developers, SREs, and DevOps engineers. Paste raw application, 
> L13: - **Universal AI & Local LLM Support:** Works with **any** API key (OpenRouter, OpenAI, Google Gemini, Anthropic, G

## 星数曲线

```mermaid
xychart-beta
    title "GrantonM/loghound 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-06"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-06 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `de26d03f016e` · [字段定义](../../DATASET.md)*
