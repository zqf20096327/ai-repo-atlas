# lukacf/meerkat

⭐ 25 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/lukacf/meerkat) · 个人维护

**给开发者的 Rust 多代理运行与编排平台**

以 Rust workspace 组织的 agent 平台，分四个产品：Core（agent 运行时，含 rkat CLI、REST/JSON-RPC/MCP 服务器与 Rust/Python/TypeScript/Web SDK）、Meta（身份、记忆、路由、审批与控制台）、Connect（agent 主导的集成安装配置）、Forge（对话式打包 agent 应用的安装器，developer alpha）。运行时统一管理执行、事件、providers、工具、持久化与多 agent 编排；提供 realm 作用域、SQLite/JSONL 存储、调度与 WorkGraph、mobs 团队通信，以及 OpenAI 兼容自托管模型接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Rust 运行时覆盖执行、providers、工具、持久化与多 agent 编排
- CLI、REST、JSON-RPC、MCP 与四种 SDK 共享同一套运行时契约
- 内置 SQLite/JSONL 持久化、调度、WorkGraph 与审批审计
- 支持注册 OpenAI 兼容自托管服务器并绑定模型别名

## 适用场景

- 从命令行运行单个 agent 或在终端/CI 中自动化任务
- 在自己的应用中通过 SDK 嵌入 agent 能力
- 编排一组长期协作的多 agent 系统
- 接入自托管模型作为 agent 后端

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A library-first Rust platform for building, hosting, and operating agents.
> L18: Meerkat is an open-source, provider-agnostic platform for AI agents. Run an
> L20: coordinated system of agents that works over time. One Rust runtime owns agent

## 星数曲线

```mermaid
xychart-beta
    title "lukacf/meerkat 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-22 24 → 2026-12-21 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `51c9b6e6995d` · [字段定义](../../DATASET.md)*
