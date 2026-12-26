# edgehero/pi-dispatch

⭐ 206 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**在自有基础设施上批量运行与管控 AI 编码代理的控制平面**

pi-dispatch 在用户自己的电脑或服务器后台运行 pi 编码代理：任务由定时、issue 标签或评论触发，在一次性密封容器中执行，受用户设定的消费限额约束，进度在本地网页控制台实时展示。支持三级参与模式（在环、近环、离环），离环模式下由第二个代理审查变更；GitHub/GitLab 项目默认止步于变更提案，合入仍由人决定。安装依赖 Docker 与 Node.js 22.19+，需自备 AI 提供商密钥或订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台并行运行多个编码代理，任务在一次性密封容器中执行
- 按任务类别设置消费限额，超限即停止
- 三级参与模式：在环观察、代理提问暂停等待、离环由第二个代理审查
- 本地网页控制台展示队列、工作器、网络规则与触发器配置

## 适用场景

- 夜间定时批量整理代码库（如添加类型标注）
- issue 打标签后自动触发修复任务并经人工审查合入
- 多人或多代理并行处理仓库维护工作时控制支出与权限

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L20: on GitHub or GitLab, the work stops by default at a proposed change, so what ships stays a person's decision.
> L24: It is free and open source. You pay your AI provider for what the agent uses, or use a subscription you already hav

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-25", "2026-12-26"]
    y-axis "stars" 197 --> 207
    line [198, 199, 200, 201, 202, 203, 202, 203, 204, 205, 206, 206]
```

2026-11-27 198 → 2026-12-26 206（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `47d09e00313b` · [字段定义](../../DATASET.md)*
