# Paja73/claude-auto-api

⭐ 10 · JavaScript · 推送 2026-10-14 · [GitHub](https://github.com/Paja73/claude-auto-api) · 个人维护

**为 Claude Code 用户快速切换 API 密钥与模型配置的 CLI 工具**

命令行工具与库，用于集中管理 Claude Code 的 API_KEY、AUTH_TOKEN 与模型选择：支持凭据登录校验、令牌过期检查与刷新、按工作区隔离配置、模型切换与任务执行，提供 login/set-model/list-models/switch-model/run/status/workspace 等 CLI 命令，并有安全备份与脱敏预览。需 Python 3.9+ 与 Claude 账户凭据，面向开发者、数据科学团队等跨项目使用 Claude 的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型间无需重新认证即可切换（switch-model/list-models）
- 按项目/团队的工作区配置隔离与版本化管理
- 凭据以受限权限存储，提供安全备份与脱敏预览
- 支持 dry-run 模式模拟操作而不发送实际请求

## 适用场景

- 在多个项目间切换不同的 Claude API 凭据与默认模型
- 团队按工作区隔离管理各自的凭据与模型偏好
- 在 CI 管道中通过环境变量接入并自动化 Claude 相关任务

## 场景标签

 · 领域:LLM 基础设施/开发工具

## 证据(README 行号)

> L9: Welcome to Claude Auto API. This tool helps you switch between API_KEY, AUTH_TOKEN, and multiple Claude models with 
> L36: - Provides a simple CLI for quick actions and repeatable workflows.
> L65: - The project ships as a command line tool and a library for integration in scripts.

## 星数曲线

```mermaid
xychart-beta
    title "Paja73/claude-auto-api 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-05 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `c166c5e3f08b` · [字段定义](../../DATASET.md)*
