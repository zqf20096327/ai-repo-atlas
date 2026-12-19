# PerryLink/dsh-auto-review

⭐ 262 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/PerryLink/dsh-auto-review) · [官网](https://www.npmjs.com/package/dsh-auto-review) · 个人维护 · 中文 README

**DeepSeek Harness 的第二模型审批插件：只读子代理裁决越界动作**

以 DSH 插件形式安装在 DeepSeek Harness 审批链上：当动作越过沙箱边界（如 bash/write），只读审查子代理（read/glob/grep 白名单工具面）读取工作区、脱敏参数与风险规则，返回 {decision, reason, riskLevel} 结构化裁决。审查器崩溃/超时/schema 不匹配走 fallbackPolicy 默认拒绝（fail-closed）；拒绝理由注入工具结果反馈给模型；裁决经 approval/asked→autoReview/verdict→approval/decided 事件可从会话日志重建。附带 dsh-eval 评估 CLI 与独立 stdio MCP 服务器（无模型、确定性规则+缓存）。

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

- 只读子代理审查：工具面限 read/glob/grep，无法再委派
- 默认失败关闭：超时/崩溃/schema 不匹配均按 fallbackPolicy 拒绝
- 完整审计链：approval/asked → autoReview/verdict → approval/decided 会话事件
- 附带 dsh-eval YAML 评估引擎与独立 stdio MCP 服务器

## 适用场景

- 让第二模型代替人工批准代理的越界命令，无人在环时兜底
- 为 DSH 代理建立带 CI 退出码的工具轨迹/prompt 回归门禁
- 向外部 MCP 客户端提供确定性的动作裁决与缓存重放

## 场景标签

 · 领域:AI Agent 安全/开发者工具

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的第二模型 AI 审批插件：当动作越过沙箱边界，一个只读审查子代理读取证据并返回带理由的裁决，默认失败关闭。0.2.1+ 宿主开箱注册随包只读 Agent Preset；宿主不具备 pres
> L114: 1. **官方接缝** —— 一个只认领自己负责的请求（`ai` 策略）的 answerer，其余请求通过 `next()` 委派；人类审批流程永远不会被短路。
> L42: 当某个动作越过沙箱边界，`dsh-auto-review` 把审批决定交给第二个模型：一个只读审查子代理读取真实工作区（经 `read`/`glob`/`grep` 白名单）、已流式传出的工具调用参数（敏感值已脱敏）、请求理由与你

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-auto-review 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 252 --> 263
    line [253, 254, 255, 256, 257, 259, 260, 261, 262, 262]
```

2026-11-20 253 → 2026-12-19 262（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ce9fb71a46a6` · [字段定义](../../DATASET.md)*
