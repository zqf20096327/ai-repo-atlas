# elchemista/spectre

⭐ 13 · Elixir · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/elchemista/spectre) · [官网](https://spectre.guide) · 组织维护

**面向企业的 Elixir AI agent 构建与运行框架**

Spectre 是用于构建和运行企业级 AI agent 的 Elixir 库生态：应用代码定义工作流，OTP 运行时监督执行，GAM（Governed Act Model）在适配器执行受治理操作前检查 agent 权限并记录行为，支持持久化存储下恢复检查点、检查操作结果与对未知结果的对账。核心抽象为 Stack（安装模型/工具/流程）、Agent（声明路由）与 Server（持有会话），路由支持 regex、bag、jaro、embedding、LLM 分类等策略组合，并支持人审批与多 Activity 并发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GAM 治理模型：权限检查、行为记录与结果对账
- Stack/Agent/Server 分层的 agent 架构与 OTP 监督执行
- 混合路由策略：regex/bag/jaro/embedding/本地或 LLM 分类器
- 持久化检查点恢复与多 Activity 并发、独立信号/取消

## 适用场景

- 构建可审计、可恢复的企业级 agent 工作流
- 对 agent 的敏感操作要求人工审批与行为记录
- 用 Elixir/OTP 实现多会话并发 agent 服务
- 将自有工具库以 Stack 安装方式接入 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: Spectre is an architecture and ecosystem of Elixir libraries for building and
> L10: operating **enterprise AI agents**. It is designed for teams that give agents
> L21: An application assembles its libraries in a **Stack**. Prism selects models,

## 星数曲线

```mermaid
xychart-beta
    title "elchemista/spectre 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9f28fa004869` · [字段定义](../../DATASET.md)*
