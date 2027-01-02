# mandarwagh9/botroster

⭐ 55 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/mandarwagh9/botroster) · 个人维护

**自托管桌面端持久 AI 队友：命名 Bot 共享一台持久电脑**

BOTROSTER 是一个 Rust 编写的自托管桌面客户端与 CLI，提供命名、长驻的 AI 代理（Bots），各自具备持久会话、记忆与日程，共享一台带浏览器（CDP 驱动）、shell 和文件系统的工作区电脑。工具调用经 hub 的策略门控审批（允许一次/本会话/拒绝），凭证由 broker 托管、Bot 不可读取；支持 cron/事件触发例程、内容寻址快照恢复、MCP 连接器与 ACP 协议接入编辑器。目前为 Pre-alpha，guest 是本机普通进程而非 VM；构建需 Rust 1.89+，浏览器工具需本机 Chromium/Chrome。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 命名长驻 Bot：持久会话、记忆、日程与相互交接
- hub 强制审批门控，凭证 broker 使 Bot 永不接触 token
- 持久工作区：内容寻址快照、CDP 浏览器、shell 与受限文件系统
- 支持 MCP 连接器与 Agent Client Protocol（ACP）接入

## 适用场景

- 让一个 Bot 持续负责简历初筛、发布说明或支出管理类事务
- 在企业内网自托管代理，策略审批与凭证不出网
- 用 cron/例程定时驱动 Bot 执行重复任务
- 给支持 ACP 的编辑器接入可代理执行的 Bot

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12: Most agent tooling gives you a chat box that resets. BOTROSTER gives you **teammates**: named,
> L86: |**Approvals in the hub**|The policy gate runs in the control plane, not in the agent, so the thing being gated can
> L88: |**Two ways in**|`botroster acp` speaks the Agent Client Protocol to any editor that does. The desktop client runs 

## 星数曲线

```mermaid
xychart-beta
    title "mandarwagh9/botroster 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-14", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 50 --> 56
    line [51, 52, 53, 54, 55, 55]
```

2026-12-04 51 → 2027-01-02 55（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5c018d6f07e2` · [字段定义](../../DATASET.md)*
