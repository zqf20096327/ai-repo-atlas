# PerryLink/dsh-auto-review

⭐ 259 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/PerryLink/dsh-auto-review) · [官网](https://www.npmjs.com/package/dsh-auto-review) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供第二模型自动审批裁决的插件**

DeepSeek Harness 的社区插件（与 DeepSeek 官方无关），在 approval/request 答复链上接入只读审查子代理：动作越过沙箱边界时，审查器通过 read/glob/grep 白名单读取脱敏证据，返回 {decision, reason, riskLevel} 结构化裁决，默认失败关闭（rejected/delegate/allow-once 三种 fallback）。拒绝理由经 callId 注入被拒工具结果；每次裁决写入仅日志会话事件，可从会话日志重建。另附带 dsh-eval 评估引擎与独立 stdio MCP 服务器（确定性规则+缓存，无模型评审）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读审查子代理返回结构化裁决 {decision, reason, riskLevel}，默认失败关闭
- 拒绝理由经 callId 注入工具结果，全部裁决可从会话日志审计重建
- 附带 dsh-eval YAML 代理评估引擎（工具轨迹/prompt 回归/压测/公平性断言，CI 退出码）
- 独立 stdio MCP 服务器以确定性规则+缓存运行，无网络无写入

## 适用场景

- 为 DSH 代理的无人在环审批配置第二模型裁决
- 用 dsh-eval 在 CI 中对代理行为做回归门禁
- 经 MCP 客户端消费确定性的工具调用风险裁决

## 场景标签

`代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的第二模型 AI 审批插件：当动作越过沙箱边界，一个只读审查子代理读取证据并返回带理由的裁决，默认失败关闭。0.2.1+ 宿主开箱注册随包只读 Agent Preset；宿主不具备 prese
> L110: 1. **官方接缝** —— 一个只认领自己负责的请求（`ai` 策略）的 answerer，其余请求通过 `next()` 委派；人类审批流程永远不会被短路。
> L111: 2. **只读审查子代理** —— 0.2.1+ 默认由随包注册的 `auto-review-reader` preset 组成（旧宿主为一次性 fork），工具面为 `read`/`glob`/`grep`，返回结构化裁决 `

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-auto-review 星数(近 10 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-13"]
    y-axis "stars" 248 --> 260
    line [249, 250, 254, 253, 254, 255, 256, 257, 259, 259]
```

2026-11-14 249 → 2026-12-13 259（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `1c0c76938533` · [字段定义](../../DATASET.md)*
