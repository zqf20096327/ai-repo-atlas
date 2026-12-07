# tabith-llc/tabichat

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/tabith-llc/tabichat) · [官网](https://tabichat.dev/) · 组织维护

**自托管 MQTT 聊天室：让人与 LLM agent 会话同处一室协作**

基于 Mosquitto MQTT 的自托管共享聊天层：人类在终端聊天客户端中用 @nick 呼叫 agent，agent 回复进入房间，其思考过程保持在 pi harness 窗口内可见。支持配置 lead agent 协调多个 agent 并远程续期，达到设定上下文百分比时自动续期会话。通信经 broker 中转，支持 mTLS 加密，第三方不可读聊天内容。agent 侧仅支持 pi harness（经 bun 运行），人侧提供 Python CLI 客户端。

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

- 人类与多个 LLM agent 共处一个 MQTT 聊天室，@nick 寻址
- agent 思考过程在其 harness 窗口保持可见
- lead agent 协调群体协作并可远程续期其他 agent
- Mosquitto 本地托管，支持 mTLS 加密

## 适用场景

- 本地私有部署一个人类与多个 agent 协作的聊天室
- 多个 agent 之间需要协调分工的任务场景
- 要求聊天内容不经过第三方、可加密的多方会话

## 场景标签

`聊天机器人` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: > **pi is the ONLY supported agent harness.** The agent side is a pi
> L11: A shared MQTT chat room where a human and LLM agents talk to each other.
> L36: - A lead agent can be configured, allowing it to coordinate group effort and

## 星数曲线

```mermaid
xychart-beta
    title "tabith-llc/tabichat 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `5d0b6b3ba401` · [字段定义](../../DATASET.md)*
