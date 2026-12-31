# buddy/claude-managed-agents

⭐ 16 · TypeScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/buddy/claude-managed-agents) · [官网](https://buddy.works/docs/ai-agents/claude-managed-agents) · 组织维护

**在 Buddy 沙箱上自托管 Claude Managed Agents 控制面**

该项目提供在 Buddy Sandboxes 上自托管运行 Claude Managed Agents（CMA）的部署方案：Anthropic 负责代理循环、会话状态与事件历史及自托管工作队列，Buddy 侧提供一个 orchestrator 沙箱作为控制面，并为每个会话生成一个运行 `ant beta:worker run` 内置工具集的 worker 沙箱。支持 webhook（默认）与 polling 两种触发模式，`bootstrap` 脚本自动化除 Anthropic Console 两个必经步骤外的全部流程；凭据边界设计使长期 Anthropic 凭据不进入 worker。需要 Node 24+、ANTHROPIC_API_KEY 与 Buddy workspace/token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- orchestrator + 每会话 worker 沙箱的架构，worker 由预置 snapshot 创建
- webhook/polling 两种触发模式可切换，polling 无需公网入口与签名密钥
- bootstrap 自动化部署流程，id 自动写回 .env
- 凭据边界：worker 仅获得单次工作项 secret，不接触长期凭据

## 适用场景

- 在自己的 Buddy 工作区自托管运行 Claude Managed Agents 会话
- 无法暴露公网 webhook 时用 polling 模式消费工作队列
- 需要按会话隔离执行环境并管理 worker 生命周期与清理

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Run the self-hosted Claude Managed Agents (CMA) path on Buddy Sandboxes.
> L5: work queue. Buddy runs the execution layer: one **orchestrator** sandbox (control

## 星数曲线

```mermaid
xychart-beta
    title "buddy/claude-managed-agents 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `22469b03d673` · [字段定义](../../DATASET.md)*
