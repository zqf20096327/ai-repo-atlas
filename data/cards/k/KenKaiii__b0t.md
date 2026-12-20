# KenKaiii/b0t

⭐ 29 · TypeScript · 推送 2026-11-19 · [GitHub](https://github.com/KenKaiii/b0t) · [官网](https://www.kenkais.com) · 个人维护

**用自然语言对话生成并运行工作流的自托管自动化平台**

b0t 是一个开源（AGPL-3.0）、可自托管的工作流自动化平台：用户向 Claude Code 用自然语言描述需求，Claude 读取 140 个模块、900+ 函数，生成工作流 JSON，经校验后保存到仪表盘，可手动运行、cron 调度、webhook 触发或接入 Telegram/Discord 机器人。模块涵盖通信、社媒、AI、数据、电商等类别，内置熔断、限流、重试、AES-256 加密、实时执行监控与多租户/角色权限。扩展方式为在 src/modules/ 添加 TypeScript 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Claude Code 对话生成、修改工作流（无需拖拽编辑器）
- 900+ 函数/140 模块，并支持 HTTP 模块调用任意 API
- 内置熔断、限流、重试、AES-256 凭据加密与实时执行监控
- 多租户架构，支持多客户隔离与角色权限控制

## 适用场景

- 定时抓取 Reddit/GitHub 内容并推送到 Slack
- 为代理机构管理多个客户的自动化任务
- 自托管替代手动串联多个 SaaS 的流程编排

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: b0t is a workflow automation platform where you create automations by talking to an AI. You know how Zapier makes y
> L44: You describe what you want to Claude Code in plain English. Claude reads through 900+ available functions across 14
> L152: |**Open source**|AGPL-3.0|No|Fair-code|No|

## 星数曲线

```mermaid
xychart-beta
    title "KenKaiii/b0t 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-21 29 → 2026-12-20 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `1533714e4fa5` · [字段定义](../../DATASET.md)*
