# PerryLink/dsh-auto-review

⭐ 265 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-auto-review) · [官网](https://www.npmjs.com/package/dsh-auto-review) · 组织维护 · 中文 README

**DeepSeek Harness 审批链的第二模型 AI 复核插件**

作为 DeepSeek Harness 的社区插件，在 approval/request 链上接入只读审查子代理：动作越过沙箱边界时读取工作区证据、脱敏后的工具参数与风险规则，返回 {decision, reason, riskLevel} 结构化裁决，拒绝理由回注给调用模型。超时/崩溃/schema 畸形均按 fallbackPolicy 默认 rejected 失败关闭，全链路事件写入会话日志可回放。可选本地 Phocinae 非生成式决策后端（127.0.0.1:8155）。声明为建议性策略、非安全内核，安装依赖 DSH >=0.4.0-rc.1 <0.5.0-0 与 Node ^24.22.3 || >=26.13.1。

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

- 只读审查子代理（仅 read/glob/grep 白名单工具面）返回结构化 allow/deny 裁决
- 默认失败关闭：异常路径经 fallbackPolicy 收口并注入 [auto-review] 可审计标记
- 配置驱动路由：ai/human/never 工具策略叠加正则 riskRules 与拒绝熔断器
- 附 dsh-eval 评估 CLI 与 dsh-auto-review-mcp 独立 MCP 服务器

## 适用场景

- 给 agent 工作流的越界审批请求加一道第二模型复核
- 审计某次审批决定在会话日志中的完整证据链
- 用本地 Phocinae 后端替代 API 调用做命令风险判定

## 场景标签

 · 领域:开发者工具/agent 安全

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的第二模型 AI 审批插件：当动作越过沙箱边界，一个只读审查子代理（或本地 Phocinae 决策模型）读取证据并返回带理由的裁决，默认失败关闭。在 `>=0.4.0-rc.1` 宿主上开箱
> L35: `dsh-auto-review` 的核心是 **DeepSeek Harness 审批审查插件**（随包另附两个可选伴生 CLI：`dsh-eval` 代理评估引擎与 `dsh-auto-review-mcp` 规则缓存版独立 
> L99: `dsh-auto-review` 在 `approval/request` answerer 链上加入第二模型：

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-auto-review 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 255 --> 266
    line [256, 257, 259, 260, 261, 262, 263, 264, 265, 265]
```

2026-12-03 256 → 2027-01-01 265（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `fecedaf03e6f` · [字段定义](../../DATASET.md)*
