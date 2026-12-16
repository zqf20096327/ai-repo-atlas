# PerryLink/dsh-auto-review

⭐ 261 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/PerryLink/dsh-auto-review) · [官网](https://www.npmjs.com/package/dsh-auto-review) · 个人维护 · 中文 README

**DeepSeek Harness 审批请求的第二模型自动审查插件**

面向 DeepSeek Harness 的社区插件：当代理动作越过沙箱边界并触发 ai 策略审批时，由只读审查子代理（随包 Agent Preset，工具面仅 read/glob/grep）读取脱敏证据并返回 {decision, reason, riskLevel} 结构化裁决；审查失败默认失败关闭（rejected/delegate/allow-once 可选），拒绝理由经 callId 注入工具结果，每次裁决可从会话日志重建。附带 YAML 驱动的代理评估引擎 dsh-eval、确定性规则的独立 MCP 服务器、Web 审查面板与 Phocinae 本地决策后端选项。默认仅接管 ai 策略请求，其余仍走人类审批链。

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

- 只读审查子代理返回结构化 {decision, reason, riskLevel} 裁决
- 失败关闭默认策略（rejected/delegate/allow-once），降级时在 status 显式标注 degraded
- 拒绝理由经 callId 注入工具结果，autoReview/* 会话事件提供完整审计链
- 附带 dsh-eval 评估引擎与仅确定性规则的独立 MCP 服务器

## 适用场景

- 给 DeepSeek Harness 代理的高危工具调用加第二模型审批门
- 会话内用 /auto-review status 与 approve 查看和覆盖裁决
- 用 dsh-eval 的 YAML 用例为 DSH 代理做回归门禁
- 通过 MCP 让外部客户端消费确定性裁决路径

## 场景标签

`代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的第二模型 AI 审批插件：当动作越过沙箱边界，一个只读审查子代理读取证据并返回带理由的裁决，默认失败关闭。0.2.1+ 宿主开箱注册随包只读 Agent Preset；宿主不具备 prese
> L110: 1. **官方接缝** —— 一个只认领自己负责的请求（`ai` 策略）的 answerer，其余请求通过 `next()` 委派；人类审批流程永远不会被短路。
> L180: |`dsh-eval`|CLI|YAML 驱动的代理评估引擎（`bin/dsh-eval.mjs`）|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-auto-review 星数(近 10 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16"]
    y-axis "stars" 249 --> 262
    line [250, 254, 253, 254, 255, 256, 257, 259, 260, 261]
```

2026-11-17 250 → 2026-12-16 261（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `619875973b9e` · [字段定义](../../DATASET.md)*
