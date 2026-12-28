# PerryLink/dsh-auto-review

⭐ 263 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-auto-review) · [官网](https://www.npmjs.com/package/dsh-auto-review) · 个人维护 · 中文 README

**给 DeepSeek Harness 审批链加第二模型复核的插件**

面向 DeepSeek Harness 宿主的社区插件：当动作越过沙箱边界并被标记为 ai 策略时，启动只读审查子代理（或本机 Phocinae 决策模型）读取工作区证据与工具调用参数，返回结构化 allow/deny 裁决与理由，拒绝理由回注给调用模型。超时、崩溃或畸形输出按 fallbackPolicy 默认失败关闭；全链路事件写入会话日志可回放。通过 dsh plugin 命令安装，兼容 DSH 0.4.0-alpha 系列，Node >=24.9.0，README 明确其为建议性策略而非安全内核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读审查子代理经 read/glob/grep 白名单读取证据，返回 {decision, reason, riskLevel} 结构化裁决
- 失败关闭：超时/崩溃/畸形输出经 fallbackPolicy（默认 rejected）收口并注入可审计标记
- 审计事件 approval/asked → autoReview/verdict → approval/decided 可从会话日志完整重建
- 可选本机 Phocinae 决策后端无需 API key，附 91 命令基准数据

## 适用场景

- 给 agent 的 bash/write 等越界操作加第二模型复核
- 需要每条自动审批决策可回放审计的团队
- 用本地决策模型替代生成式审查以降低延迟与成本

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的第二模型 AI 审批插件：当动作越过沙箱边界，一个只读审查子代理（或本地 Phocinae 决策模型）读取证据并返回带理由的裁决，默认失败关闭。在 `>=0.4.0-alpha.1` 宿主
> L31: `dsh-auto-review` 的核心是 **DeepSeek Harness 审批审查插件**（随包另附两个可选伴生 CLI：`dsh-eval` 代理评估引擎与 `dsh-auto-review-mcp` 规则缓存版独立 
> L93: `dsh-auto-review` 在 `approval/request` answerer 链上加入第二模型：

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-auto-review 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-28"]
    y-axis "stars" 254 --> 264
    line [255, 256, 257, 259, 260, 261, 262, 263]
```

2026-11-29 255 → 2026-12-28 263（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `33162498d489` · [字段定义](../../DATASET.md)*
