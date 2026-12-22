# PerryLink/dsh-doublecheck

⭐ 63 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-doublecheck) · [官网](https://www.npmjs.com/package/dsh-doublecheck) · 组织维护 · 中文 README

**DeepSeek Harness 插件：交付前门禁裁决可交付/返工**

面向 DeepSeek Harness 的社区插件（Apache-2.0），由 grill 与 guard 两个插件行组成：前者提供 4 项纪律技能与 3 个模型工具，把 grill→design→red→green→review→verify 六阶段工程纪律落进会话；后者提供 remind/warn/block 三档门禁与四阶段交付裁决（需求、测试证据、实现一致性、评审结论），输出可贴入 PR 的 gate-report.md 与供 CI 消费的 gate-report.json/SARIF。所有事实从持久会话日志重放折叠，恢复会话后结果一致。要求 DSH 0.3.0-rc.4 至 0.4 以下、Node 24.9–25。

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

- 四阶段交付门禁：任一红灯即判 rework，报告含裁决、红灯数与阶段
- 需求与测试证据阶段零模型调用，全部从持久会话日志重放折叠
- 只读评审沙箱（仅 read/glob/grep），零外部网络请求，落盘前密钥脱敏
- doublecheck-gate CLI 将报告转为 JSON 或 SARIF 2.1.0 供 CI 使用

## 适用场景

- AI 编码代理交付代码前强制检验需求与测试证据
- 把门禁报告接入 CI 流水线作为 PR 状态检查
- 多轮会话恢复后仍需可重放、可审计的交付证据

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: *Delivery quality gate for DeepSeek Harness: grill the requirements, test the implementation, prove the delivery, a
> L22: `dsh-doublecheck` 由 `doublecheck-grill` 与 `doublecheck-guard` 两个插件行组成，共同监听同一份可重放的持久会话日志。它将 `grill → design → red → 

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-doublecheck 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-06", "2026-12-22"]
    y-axis "stars" 60 --> 64
    line [61, 62, 63, 63]
```

2026-11-23 61 → 2026-12-22 63（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `c8be8332041b` · [字段定义](../../DATASET.md)*
