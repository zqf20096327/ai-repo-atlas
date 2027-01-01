# PerryLink/dsh-doublecheck

⭐ 64 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-doublecheck) · [官网](https://www.npmjs.com/package/dsh-doublecheck) · 组织维护 · 中文 README

**DeepSeek Harness 的交付质量门禁插件：验需求、测实现、裁决交付**

面向 DeepSeek Harness 的社区插件，由 doublecheck-grill 与 doublecheck-guard 两行组成，将 grill→design→red→green→review→verify 六阶段工程纪律落成技能、工具与四阶段门禁。所有纪律事实从可重放的持久会话日志折叠，需求与测试证据阶段零模型调用，实现一致性经只读分叉评审，任一红灯判返工；输出贴 PR 的 gate-report.md、供 CI 消费的 JSON/SARIF。限制：依赖 DSH 特定版本区间与 Node 24.9+/26.x。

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

- 四阶段交付门禁（需求/测试/一致性/评审），任一红灯即判 rework
- 全部证据从持久会话日志重放折叠，恢复或分叉会话结果一致
- CLI 可将报告序列化为 SARIF 2.1.0，接入 GitHub Code Scanning
- 零外联设计，报告仅含计数/id/严重度/裁决并脱敏

## 适用场景

- AI 编码会话交付前按门禁判定可交付或返工
- 在 CI 流水线中把门禁报告作为 PR 状态检查
- 复用 dsh-auto-review 裁决或本地只读评审做实现一致性检查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: *Delivery quality gate for DeepSeek Harness: grill the requirements, test the implementation, prove the delivery, a
> L24: `dsh-doublecheck` 由 `doublecheck-grill` 与 `doublecheck-guard` 两个插件行组成，共同监听同一份可重放的持久会话日志。它将 `grill → design → red → 
> L60: - **四阶段交付门禁（`/gate run`）**：依次折叠需求询问（0 模型调用）、测试证据（0 模型调用，识别退出码与覆盖率）、实现一致性（只读分叉评审者）与评审结论（自动复用 `dsh-auto-review` 或本地评审

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-doublecheck 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-28", "2027-01-01"]
    y-axis "stars" 61 --> 65
    line [62, 63, 64, 64]
```

2026-12-02 62 → 2027-01-01 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6e85d4468c33` · [字段定义](../../DATASET.md)*
