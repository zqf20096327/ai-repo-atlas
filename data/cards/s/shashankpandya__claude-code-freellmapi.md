# shashankpandya/claude-code-freellmapi

⭐ 54 · PowerShell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/shashankpandya/claude-code-freellmapi) · [官网](https://shashankpandya.github.io/claude-code-freellmapi/) · 个人维护

**用免费 LLM 提供商运行 Claude Code 的安装配置指南**

独立的环境搭建指南与脚本集，非可安装软件包：通过 FreeLLMAPI 本地端点（支持 Docker 一行命令、Compose 或源码安装）聚合多家 LLM 提供商的免费额度，提供路由与故障转移，并以 Anthropic /v1/messages 格式让 Claude Code 直连；文档覆盖 Windows/macOS/Linux 三平台安装步骤、doctor 健康检查脚本、模型路由映射、常见错误排查。README 明确声明与 FreeLLMAPI、LiteLLM、Anthropic 无隶属关系，LiteLLM 为可选前置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FreeLLMAPI 将多家免费额度聚合到单一本地端点（:3001），带路由与故障转移
- 以 Anthropic /v1/messages 格式使 Claude Code 直接连接
- doctor 脚本逐跳检测链路并输出修复提示（PowerShell 与 Shell 两版）
- 支持 Opus/Sonnet/Haiku 到后端模型的映射路由

## 适用场景

- 在 Windows/macOS/Linux 上把 Claude Code 接到免费 LLM 提供商
- 排查 Claude Code 到本地网关链路的连接报错
- 为免费模型配置限速与用量预算并选择可用模型

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: FreeLLMAPI stacks the free tiers of many LLM providers behind one local endpoint, with routing and failover. It als
> L25: This repo is an independent **setup guide with scripts**: it is not an installable package or a Claude "skill" zip,

## 星数曲线

```mermaid
xychart-beta
    title "shashankpandya/claude-code-freellmapi 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 25 --> 56
    line [27, 28, 31, 32, 33, 34, 35, 36, 38, 39, 40, 44, 45, 46, 47, 48, 52, 53, 54]
```

2026-12-03 27 → 2027-01-01 54（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `497a19c40aca` · [字段定义](../../DATASET.md)*
