# Th0rgal/orb

⭐ 736 · Lean · 推送 2026-12-09 · [GitHub](https://github.com/Th0rgal/orb) · [官网](https://orb.thomas.md) · 个人维护

**面向开发者的多代理编排客户端：统一连接 AI 供应商、机器与代理框架**

Orb 是一个多代理编排平台的客户端，配合后端 Core（原 sandboxed.sh）运行。用户可将订阅账号、API key 与本地硬件接入，在本地电脑、自有服务器或云端代理（Hermes/Grok Bot/Cursor Cloud）三种模式下运行 Claude Code、Codex、Antigravity、OpenCode、Grok 等代理框架，并从桌面端或 Android 端继续与监督对话。机制上支持实时转向、/btw 侧边代理、任务唤醒与中断恢复、工作区跨机迁移；后端用 Lean 4 编写并带形式化验证的决策内核。iOS 客户端已停止。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种执行模式：本地电脑、自有服务器/远程机器、云端代理
- 接入订阅账号与 API key，经 CLIProxyAPI Plus 做路由与轮换
- Lean 4 形式化验证决策内核，MCP 控制面可供协调器使用
- 桌面端不用 Chromium/Node.js，以原生 WebKit shell 与 Lean 4 daemon 构建

## 适用场景

- 在本地与远程机器间统一调度多个编码代理
- 用订阅账号或 API key 为代理配置模型推理路由
- 从桌面或 Android 继续和监督长时间运行的任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  All your AI providers, machines, and agent harnesses in one place.
> L84: **Orb is the client; Core is its backend.**
> L87: formal Lean 4 decision kernel (`lean/Orb/Kernel.lean`, `lean/Orb/Spec.lean`) for orchestration, proxy and mission l

## 星数曲线

```mermaid
xychart-beta
    title "Th0rgal/orb 星数(近 16 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-11"]
    y-axis "stars" 712 --> 738
    line [714, 716, 717, 718, 720, 719, 720, 723, 724, 725, 729, 730, 733, 735, 736, 736]
```

2026-11-12 714 → 2026-12-11 736（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b6e15a64872a` · [字段定义](../../DATASET.md)*
