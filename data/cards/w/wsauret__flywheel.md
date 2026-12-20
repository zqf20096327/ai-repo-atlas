# wsauret/flywheel

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/wsauret/flywheel) · [官网](https://flywl.sh) · 个人维护

**跨终端/网页/手机/VS Code 的持续运行编码 agent**

开源编码 agent，以终端 TUI 为主客户端，并提供网页、手机与 VS Code 扩展客户端，所有客户端共享同一实时会话。核心机制：将多个订阅账号与 API key 池化，额度耗尽自动切换账号/供应商；支持多 agent 工作流（构建、审查、修复、验证并行）；会话持久化，崩溃、更新、关窗后继续运行；按角色配置模型与 effort；项目绑定 profile 隔离工作与个人订阅。安装脚本支持 macOS/Linux/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 订阅与 API key 池化，额度耗尽自动切换账号或供应商
- 多 agent 工作流：构建、审查、修复、验证并行，可设 token/时间预算
- 会话持久化：崩溃、更新、关闭客户端后继续运行
- 终端/网页/手机/VS Code 客户端共享同一实时会话

## 适用场景

- 同时使用多个模型订阅时自动调度额度、避免手动重试
- 大任务拆给多 agent 团队并行构建与审查
- 在手机上跟进并回复家中/云端机器上运行的 agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Flywheel is an open-source coding agent for your terminal, your browser, your phone, and VS Code.
> L29: - **Every subscription you pay for, in one pool.** Sign in to Claude, ChatGPT, GitHub Copilot, SuperGrok, and OpenC

## 星数曲线

```mermaid
xychart-beta
    title "wsauret/flywheel 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-09", "2026-12-20"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-21 19 → 2026-12-20 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8502a70dfbb0` · [字段定义](../../DATASET.md)*
