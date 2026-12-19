# Th0rgal/orb

⭐ 738 · Lean · 推送 2026-12-19 · [GitHub](https://github.com/Th0rgal/orb) · [官网](https://orb.thomas.md) · 个人维护

**从桌面与 Android 统一编排 AI agent 运行环境与模型接入的客户端**

Orb 是多 agent 编排平台的客户端，后端为 Core（原 sandboxed.sh）。用户可将本地机器、自有服务器或托管云 agent 作为执行环境，选择 Claude Code、Codex、OpenCode、Grok 等 harness 及模型发起任务；通过 Providers 页签登录订阅账号或经 CLIProxyAPI Plus 代理完成推理路由与多账号轮换。桌面端基于 SolidJS 与原生 WebKit shell，后端用 Lean 4 编写并带形式化决策内核。iOS 客户端已停用，仅提供 Desktop 与 Android。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持本地电脑、私有云机器、云 agent 三种执行模式
- 支持 Claude Code/Codex/Antigravity/OpenCode/Grok 等 harness 与实时模型/effort 控制
- 通过订阅账号或 CLIProxyAPI Plus 代理接入模型推理并做账号轮换
- Lean 4 形式化决策内核；桌面端不打包 Chromium/Node.js

## 适用场景

- 在桌面与 Android 上统一管理多个编码 agent 任务
- 把自有服务器注册为远程执行机并隔离容器运行 agent
- 用订阅账号经代理为编码 agent 路由模型推理
- 长任务跨机器迁移与中断后自动恢复

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  All your AI providers, machines, and agent harnesses in one place.
> L6:  Connect your subscriptions, API keys, and local hardware to your machines, and orchestrate every agent harness from
> L84: **Orb is the client; Core is its backend.**

## 星数曲线

```mermaid
xychart-beta
    title "Th0rgal/orb 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 718 --> 739
    line [719, 720, 723, 724, 725, 729, 730, 733, 735, 736, 737, 738, 738]
```

2026-11-20 719 → 2026-12-19 738（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6791b900bdb8` · [字段定义](../../DATASET.md)*
