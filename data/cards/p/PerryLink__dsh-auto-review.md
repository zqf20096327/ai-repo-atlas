# PerryLink/dsh-auto-review

⭐ 256 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/dsh-auto-review) · [官网](https://www.npmjs.com/package/dsh-auto-review) · 个人维护 · 中文 README

**为 DeepSeek Harness 审批请求提供第二模型自动裁决的插件**

面向 DeepSeek Harness 的社区插件：在 approval/request answerer 链上加入只读审查子代理，读取脱敏后的工具调用参数与工作区证据，返回 {decision, reason, riskLevel} 结构化裁决，默认失败关闭（fallback 走 rejected/delegate/allow-once），拒绝理由经 callId 注入工具结果。支持 ai/human/never 工具策略路由、风险规则、拒绝熔断器与 /auto-review 会话命令，全部决策可从会话日志重建。附带 YAML 驱动的 dsh-eval 评估引擎和独立 stdio MCP 服务器（确定性规则+缓存，无模型评审）。通过 dsh plugin add 安装，运行需 dsh CLI 环境。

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

- 只读审查子代理（read/glob/grep 白名单）返回结构化 allow/deny 裁决
- 失败关闭默认策略：审查器崩溃/超时/schema 不匹配均走 fallbackPolicy
- 拒绝理由经 callId 回注被拒工具结果，决策可从会话日志完整重建
- 附带 dsh-eval 评估引擎与独立 stdio MCP 服务器

## 适用场景

- 让第二个模型自动裁决代理的越界工具调用，减少人工审批
- 为 bash/write 等工具配置 ai/human/never 路由与风险规则
- 用 dsh-eval 对 DSH 代理做工具轨迹与 prompt 回归的 CI 门禁
- 通过 MCP 服务器让外部客户端消费确定性裁决路径

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的第二模型 AI 审批插件：当动作越过沙箱边界，一个只读审查子代理读取证据并返回带理由的裁决，默认失败关闭。
> L40: 当某个动作越过沙箱边界，`dsh-auto-review` 把审批决定交给第二个模型：一个只读审查子代理读取真实工作区（经 `read`/`glob`/`grep` 白名单）、已流式传出的工具调用参数（敏感值已脱敏）、请求理由与你
> L153: **组合顺序。** answerer 在其注册位置运行于瀑布中：如果人类 UI answerer 被组合在 `auto-review` 行**之前**，则人类先应答，审查器只能看到被下游委派的部分。用 `dsh --profil

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-auto-review 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-12-03", "2026-12-07"]
    y-axis "stars" 238 --> 257
    line [239, 247, 248, 249, 250, 254, 253, 254, 255, 256, 256]
```

2026-11-07 239 → 2026-12-07 256（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `93a68bae4640` · [字段定义](../../DATASET.md)*
