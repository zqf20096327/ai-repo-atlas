# mahmoudsegni/delivery-agent

⭐ 3 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/mahmoudsegni/delivery-agent) · 个人维护

**面向 on-prem 团队的 AI 交付经理：人审批的冲刺/站会/风险代理**

面向 on-prem Azure DevOps/TFS 环境的 AI 交付管理器：读取同步的 backlog，生成冲刺草案（含容量核算与假期折算）、通过 Telegram/Slack/Webex 收集异步站会、跨任务状态与站会回答检测阻塞与风险、基于实时任务状态给发布就绪度评分，并生成 PR 分诊摘要。核心机制是提案-审批门：所有变更操作先作为 proposal，由人在 Web UI 或聊天中批准后才写入 tracker；提供只读 MCP 端点供 Claude/Cursor 等客户端查询。LLM 功能需 Groq API key，或以 DEMO_MODE 重放录制响应。Docker Compose 一键启动，含虚构演示团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提案-审批门：agent 不能自行写 tracker，一切变更需人批准
- 异步 Telegram 站会收集与摘要，休会/请假成员自动跳过
- 发布就绪度置信模型基于实时任务状态而非回放历史
- 只读 MCP 端点提供 10 个工具（快照/预测/阻塞/容量等）

## 适用场景

- on-prem 内网环境下让 LLM agent 辅助冲刺规划且数据不出网
- 团队用聊天工具异步完成站会并汇总到频道
- 在 Telegram/Slack 里直接批准或拒绝 agent 的提案

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L15: Off-the-shelf delivery tools stop at dashboards. LLM agents that write to your
> L79: Every mutating action is a **proposal** until a human approves it in the web
> L199: The backend exposes a read-only Model Context Protocol

## 星数曲线

```mermaid
xychart-beta
    title "mahmoudsegni/delivery-agent 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e2654db366f9` · [字段定义](../../DATASET.md)*
