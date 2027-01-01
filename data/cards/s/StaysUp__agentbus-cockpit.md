# StaysUp/agentbus-cockpit

⭐ 45 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/StaysUp/agentbus-cockpit) · [官网](https://agentbus.art) · 组织维护

**AgentBus 的自托管浏览器控制台：查看会话、模型调用与成本**

面向 AgentBus 平台的参考控制台，通过公开 API 展示 agent 会话、每个回合、每次模型调用及其成本。AgentBus 发布版内置该控制台（agentbus up 即可使用），本仓库供开发者修改控制台本身，提供 Vite 开发服务器、构建与测试脚本。使用需运行同版本 AgentBus 并从数据目录复制 token 连接；也支持 ?recorded 打开录制样例。许可为免费使用，但不得作为竞争产品出售，发布两年后转为 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 展示 agent 会话、每个回合的模型调用与成本
- 仅使用公开 AgentBus API，程序可读取相同数据
- 支持多机管理与 API key 权限行配置
- 发布版随 AgentBus 二进制打包分发

## 适用场景

- 查看 agent 会话中每次模型调用的明细与成本
- 在同一对话里把消息发给不同的 agent 并查看回复
- 管理多台机器上的 runner 审批与 API key 权限

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L13: It shows your agents' sessions, every turn, every model call and its cost. It uses only the public
> L16: **The cockpit ships inside AgentBus.** `agentbus up` serves it on its own address and opens it
> L21: This repository is for working on the cockpit itself, with its dev server.

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus-cockpit 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 18 --> 47
    line [20, 21, 22, 25, 26, 27, 28, 29, 30, 33, 38, 39, 40, 42, 44, 45]
```

2026-12-03 20 → 2027-01-01 45（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `752e2c9a5e7c` · [字段定义](../../DATASET.md)*
