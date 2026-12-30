# secureagentics/Adrian-OSS

⭐ 617 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/secureagentics/Adrian-OSS) · [官网](https://secureagentics.ai) · 组织维护

**AI agent 运行时安全引擎：拦截恶意工具调用与提示注入**

Secure Agentics 开发的开源运行时安全监控与控制引擎，对齐 AARM。它同时分析 agent 活动日志（工具调用、动作、输出）与推理轨迹，检测恶意、偏离授权范围的行为，可在动作落地前介入（audit 或 block 模式）。提供 Python SDK（适配 LangChain/LangGraph、Anthropic SDK）、TypeScript SDK 与 Claude Code 插件；可通过托管仪表盘使用，也可用 Docker 自托管，内置 Llama.cpp 容器运行本地 Gemma 分类器实现完全离线部署。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 行为+推理双通道分析，支持 audit/block 两种介入模式
- Python/TypeScript SDK，两行代码包装现有 LangChain/LangGraph agent
- Claude Code 插件实时分类每次工具调用，无需改代码
- 自托管内置 Llama.cpp + 本地 Gemma 分类器，数据不出机器

## 适用场景

- 为生产环境 agent 加运行时安全层，拦截数据外泄与提权动作
- 检测直接/间接提示注入与工具投毒
- 合规场景下离线自托管监控 agent 行为

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L18: Adrian is an open-source, AARM-aligned runtime security monitoring and control engine for AI agents. It analyses bo
> L35: Most agent monitoring stops at activity logs: APIs, MCP, DB interactions, tool calls, etc. Adrian enhances this by 
> L87: Adrian supports entirely offline, data sovereign deployments using just a handful of docker commands. This reposito

## 星数曲线

```mermaid
xychart-beta
    title "secureagentics/Adrian-OSS 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-30"]
    y-axis "stars" 601 --> 618
    line [602, 603, 605, 609, 610, 612, 613, 615, 616, 617, 617]
```

2026-12-02 602 → 2026-12-30 617（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `21f8d100b290` · [字段定义](../../DATASET.md)*
