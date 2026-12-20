# PerryLink/dsh-auto-review

⭐ 262 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-auto-review) · [官网](https://www.npmjs.com/package/dsh-auto-review) · 个人维护 · 中文 README

**面向 DeepSeek Harness 的第二模型审批自动审查插件**

以 DeepSeek Harness 插件形式接入审批链：当动作越过沙箱边界时，由只读审查子代理读取工作区证据（read/glob/grep 白名单）、脱敏后的工具调用参数与风险规则，返回结构化 allow/deny 裁决；审查失败按 fallbackPolicy 默认失败关闭，拒绝理由回注给调用模型，全程可从会话日志（approval/asked → autoReview/verdict → approval/decided）重建。附带 dsh-eval 代理评估引擎、stdio MCP 服务器与 Web 审查面板。宿主不支持 preset 注册时降级为无工具审查并在 status 中标注。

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

- 只读审查子代理（read/glob/grep 工具面）返回结构化裁决 {decision, reason, riskLevel}
- 失败关闭默认策略与拒绝熔断器（每轮 3 次连续拒绝等阈值）
- dsh-eval YAML 驱动评估引擎，六类断言族与 CI 退出码门禁
- 独立 stdio MCP 服务器提供确定性规则+缓存裁决（无模型评审）

## 适用场景

- 为 DeepSeek Harness 代理会话的越界操作自动补充第二模型审批
- 无人值守运行代理时对 bash/write 等工具做 AI 审查并保留审计链
- 用 dsh-eval 为 DSH 代理建立回归门禁（工具轨迹/prompt/压测断言）
- 通过 MCP 让外部客户端复用风险规则做确定性动作检查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的第二模型 AI 审批插件：当动作越过沙箱边界，一个只读审查子代理读取证据并返回带理由的裁决，默认失败关闭。0.2.1+ 宿主开箱注册随包只读 Agent Preset；宿主不具备 pres
> L42: 当某个动作越过沙箱边界，`dsh-auto-review` 把审批决定交给第二个模型：一个只读审查子代理读取真实工作区（经 `read`/`glob`/`grep` 白名单）、已流式传出的工具调用参数（敏感值已脱敏）、请求理由与你
> L114: `dsh-auto-review` 在 `approval/request` answerer 链上加入第二模型：

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-auto-review 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 252 --> 263
    line [253, 254, 255, 256, 257, 259, 260, 261, 262, 262]
```

2026-11-21 253 → 2026-12-20 262（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `7be45f981551` · [字段定义](../../DATASET.md)*
