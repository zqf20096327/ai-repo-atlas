# PerryLink/dsh-auto-review

⭐ 265 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/PerryLink/dsh-auto-review) · [官网](https://www.npmjs.com/package/dsh-auto-review) · 个人维护 · 中文 README

**给 DeepSeek Harness 审批链加第二模型复核的开发者插件**

面向 DeepSeek Harness（DSH）的社区审批插件：当动作越过沙箱边界并命中 `ai` 策略时，启动只读审查子代理（或本机 Phocinae 决策服务）读取工作区证据、脱敏参数与风险规则，返回 `{decision, reason, riskLevel}` 结构化裁决；失败/超时按 `fallbackPolicy` 默认 `rejected` 收口（失败关闭），裁决写入仅日志会话事件，可按 `approval/asked → autoReview/verdict → approval/decided` 重建。裁决为建议性策略，官方定位非安全内核；另附可选伴生 CLI `dsh-eval` 与 MCP 服务器。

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

- 只读审查子代理返回结构化 allow/deny 裁决与理由
- 默认失败关闭（超时/崩溃/schema 畸形走 fallbackPolicy）
- 全链路审计事件可从会话日志完整回放
- 支持生成式模型或本机 Phocinae 非生成式决策后端

## 适用场景

- 让第二个模型对代理的越界动作给出带理由的审批建议
- 对 bash/write 等工具调用做可审计的自动复核
- 在 CI 中用 dsh-eval 对代理行为做回归断言
- 通过 MCP 服务器向外部客户端提供确定性风险规则缓存

## 场景标签

`代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的第二模型 AI 审批插件：当动作越过沙箱边界，一个只读审查子代理（或本地 Phocinae 决策模型）读取证据并返回带理由的裁决，默认失败关闭。在 `>=0.4.0-rc.1` 宿主上开箱
> L35: `dsh-auto-review` 的核心是 **DeepSeek Harness 审批审查插件**（随包另附两个可选伴生 CLI：`dsh-eval` 代理评估引擎与 `dsh-auto-review-mcp` 规则缓存版独立 
> L97: `dsh-auto-review` 在 `approval/request` answerer 链上加入第二模型：

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-auto-review 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 254 --> 266
    line [255, 256, 257, 259, 260, 261, 262, 263, 264, 265]
```

2026-12-02 255 → 2026-12-31 265（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `2ac25c7df754` · [字段定义](../../DATASET.md)*
