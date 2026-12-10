# Th0rgal/orb

⭐ 736 · Lean · 推送 2026-12-09 · [GitHub](https://github.com/Th0rgal/orb) · [官网](https://orb.thomas.md) · 个人维护

**统一管理 AI 提供商、机器与 agent 编排的客户端+后端**

Orb 是多 agent 编排客户端，Core（前 sandboxed.sh）为其后端；支持将订阅账号、API key 与本地硬件接入，从桌面与 Android 端编排 Claude Code、Codex、OpenCode、Grok 等 agent harness。运行位置可选本机、自有服务器/隔离容器工作区或云 agent（Hermes、Grok Bot、Cursor Cloud）。桌面端以 SolidJS+原生 WebKit shell 与 Lean 4 后端构建，官方给出与 Electron 类 IDE 的体积/内存/CPU 对比数据；iOS 版已停用，通过 CLIProxyAPI Plus 做多账号推理路由与轮换。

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

- 三种执行模式：本机、自有云机器、云 agent（Hermes/Grok Bot/Cursor Cloud）
- 订阅账号 OAuth 登录、令牌续期、配额查看与多账号路由轮换（CLIProxyAPI Plus）
- 桌面端不打包 Chromium/Node.js，Lean 4 后端含形式化决策内核
- 长任务支持：定时唤醒、中断自动恢复、跨机器工作区迁移

## 适用场景

- 从桌面或 Android 统一编排多个 coding agent harness
- 把自有服务器注册为 agent 执行机器并用隔离容器工作区
- 用订阅账号池为 coding agent 做推理路由与轮换

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  All your AI providers, machines, and agent harnesses in one place.
> L84: **Orb is the client; Core is its backend.**
> L133: |`Th0rgal/orb` *(this repo)*|100% Lean 4 multi-agent orchestration server & node runtime (`OrbCore`, `OrbNode`, `O

## 星数曲线

```mermaid
xychart-beta
    title "Th0rgal/orb 星数(近 17 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10"]
    y-axis "stars" 711 --> 738
    line [713, 714, 716, 717, 718, 720, 719, 720, 723, 724, 725, 729, 730, 733, 735, 736, 736]
```

2026-11-11 713 → 2026-12-10 736（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `484ce0f03684` · [字段定义](../../DATASET.md)*
