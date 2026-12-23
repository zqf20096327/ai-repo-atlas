# Th0rgal/orb

⭐ 740 · Lean · 推送 2026-12-22 · [GitHub](https://github.com/Th0rgal/orb) · [官网](https://orb.thomas.md) · 个人维护

**给开发者的多 agent 编排客户端：统一连接 provider、机器与 agent harness**

Orb 是一个客户端应用，后端为 Core，用于在桌面与 Android 上编排 coding agent harness（Claude Code、Codex、Antigravity、OpenCode、Grok）。支持三种执行位置：本机、自有服务器（隔离容器工作区）、云 agent（Hermes、Grok Bot、Cursor Cloud）。通过 OAuth 登录订阅账号或经 CLIProxyAPI Plus 代理做推理路由与账号轮换。后端用 Lean 4 实现，含形式化验证的决策内核；桌面端不捆绑 Chromium/Node.js，自带与 Electron IDE 的资源占用对比表。iOS 应用已停用。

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

- 在桌面/Android 客户端编排本地、私有云与云三类 agent harness
- 订阅账号登录与 CLIProxyAPI Plus 代理的推理路由/轮换
- Lean 4 后端与形式化验证决策内核（含 ABI 清单与内核审计）
- 桌面端不捆绑 Chromium/Node.js，附带资源占用对比数据

## 适用场景

- 在多台远程机器上统一启动和监控 coding agent 任务
- 把多个订阅/API key 账号接到本地或云端 agent 上做推理路由
- 中断后自动恢复长时任务并跨机器迁移工作区

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  All your AI providers, machines, and agent harnesses in one place.
> L88: **Orb is the client; Core is its backend.**
> L137: |`Th0rgal/orb` *(this repo)*|Multi-agent orchestration platform (`OrbCore`, `OrbNode`, `OrbLocald`) backed by a fo

## 星数曲线

```mermaid
xychart-beta
    title "Th0rgal/orb 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 717 --> 742
    line [719, 720, 723, 724, 725, 729, 730, 733, 735, 736, 737, 738, 740, 740]
```

2026-11-24 719 → 2026-12-23 740（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d86090ace9e0` · [字段定义](../../DATASET.md)*
