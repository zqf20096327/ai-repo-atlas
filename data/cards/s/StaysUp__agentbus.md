# StaysUp/agentbus

⭐ 257 · Go · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**编码 agent 的跨厂商中间件：统一网关记录每次模型调用与成本**

以 Go 编写的本地网关，介于既有编码 agent（Claude Code、Codex、Antigravity、OpenCode 或任意 OpenRouter 模型）与模型厂商之间，记录每轮对话与每次模型调用的内容及成本。支持多 agent 在同一会话中互相问答与复核；Copy 会话在文件夹副本中运行、由用户审阅后 Apply 或 Discard。通过订阅登录或 API key（含 OpenRouter）接入模型，数据保留在本机。需 macOS/Linux 且已安装相应 agent 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一网关记录每次模型调用的完整请求、回复与成本
- 多厂商 agent 同会话协作：一方提问、另一方复核并回写会话
- Copy/Direct/Locked 三种会话模式，Copy 模式写入文件夹副本待审阅
- 订阅或 API key 双通道接入，代理登录不改动 ~/.claude 等原有配置

## 适用场景

- 统一查看多个编码 agent 的模型调用与开销
- 让 Claude Code 跑在 OpenRouter 提供的任意模型上
- 让 agent 的改动先进副本，审阅后再应用到工作目录
- 让不同厂商的 agent 互相检查彼此的答案

## 场景标签

`多智能体` `LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: AgentBus sits between your coding agents and every model vendor. It runs the agents you already
> L18: - **You see every model call**, and what it cost: exactly what each model was sent, piece by piece,

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 19 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 3 --> 280
    line [26, 37, 40, 59, 60, 62, 67, 71, 75, 77, 78, 81, 86, 89, 93, 95, 96, 238, 257]
```

2026-11-10 26 → 2026-12-05 257（+231）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `80127b7ded5c` · [字段定义](../../DATASET.md)*
