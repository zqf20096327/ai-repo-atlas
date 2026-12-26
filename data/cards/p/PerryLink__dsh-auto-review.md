# PerryLink/dsh-auto-review

⭐ 262 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/PerryLink/dsh-auto-review) · [官网](https://www.npmjs.com/package/dsh-auto-review) · 组织维护 · 中文 README

**DeepSeek Harness 审批链的第二模型只读复核插件**

面向 DeepSeek Harness 的社区插件：当动作越过沙箱边界且策略标记为 ai 时，只读审查子代理（或本地 Phocinae 决策模型）读取工作区证据、脱敏参数与风险规则，返回结构化 allow/deny 裁决。失败关闭为默认（fallbackPolicy: rejected），裁决事件写入会话日志可完整回放；宿主缺 preset 能力时自动降级为无工具审查。附带 dsh-eval 评估引擎与独立 MCP 服务器两个可选伴生 CLI。声明为建议性策略，非安全内核。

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

- 只读审查子代理读取工作区证据，返回 {decision, reason, riskLevel} 结构化裁决
- 失败关闭默认策略，超时/崩溃/畸形输出均确定性收口并带可审计标记
- 全链路事件 approval/asked → verdict → approval/decided 可从会话日志回放
- 可选本机 Phocinae 后端无需 API key，附带 dsh-eval 评估 CLI 与 MCP 服务器

## 适用场景

- 给 agent 的越界工具调用加第二模型复核
- 对 bash/write 等高风险工具按 riskRules 做自动裁决
- 在 CI 中用 dsh-eval 做代理评估与回归断言

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的第二模型 AI 审批插件：当动作越过沙箱边界，一个只读审查子代理（或本地 Phocinae 决策模型）读取证据并返回带理由的裁决，默认失败关闭。在 `>=0.4.0-alpha.1` 宿主
> L31: `dsh-auto-review` 的核心是 **DeepSeek Harness 审批审查插件**（随包另附两个可选伴生 CLI：`dsh-eval` 代理评估引擎与 `dsh-auto-review-mcp` 规则缓存版独立 
> L92: `dsh-auto-review` 在 `approval/request` answerer 链上加入第二模型：

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-auto-review 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-26"]
    y-axis "stars" 254 --> 263
    line [255, 256, 257, 259, 260, 261, 262, 262]
```

2026-11-27 255 → 2026-12-26 262（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `dcd441b64d9a` · [字段定义](../../DATASET.md)*
