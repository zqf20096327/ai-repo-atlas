# PerryLink/dsh-doublecheck

⭐ 63 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/PerryLink/dsh-doublecheck) · [官网](https://www.npmjs.com/package/dsh-doublecheck) · 组织维护 · 中文 README

**DeepSeek Harness 交付质量门禁插件：先拷问需求再裁决交付**

由 grill 与 guard 两个插件行组成的 DeepSeek Harness 社区插件，将 grill→design→red→green→review→verify 六阶段工程纪律落成内置技能、模型工具与四阶段交付门禁。所有纪律事实从持久会话日志重放折叠，需求与测试证据阶段零模型调用，任一红灯即判返工，输出可贴入 PR 的 gate-report.md 与供 CI 消费的 JSON/SARIF。要求 DSH 0.3.x 与 Node 24.x，声明零外联。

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

- 四阶段交付门禁：需求询问、测试证据、实现一致性、评审结论
- 需求与测试证据阶段零模型调用，全程从持久会话日志重放折叠
- CI 无损输出：gate-report 转 JSON 或 SARIF 2.1.0，退出码区分可交付/返工/错误
- 三档门禁强度 remind/warn/block 与可选分叉对抗式评审

## 适用场景

- 在 AI 编码助手交付前强制核验需求与测试证据
- 把交付裁决接入 CI 流水线与 GitHub Code Scanning
- 团队会话恢复或分叉后获得一致的门禁结果

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: **把交付从「自称完成」变成有证据的裁决：需求先拷问，测试先红后绿，交接之前由四阶段门禁给出可交付 / 返工。**
> L10: *Delivery quality gate for DeepSeek Harness: grill the requirements, test the implementation, prove the delivery, a
> L24: `dsh-doublecheck` 由 `doublecheck-grill` 与 `doublecheck-guard` 两个插件行组成，共同监听同一份可重放的持久会话日志。它将 `grill → design → red → 

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-doublecheck 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-26"]
    y-axis "stars" 61 --> 64
    line [62, 63, 63]
```

2026-11-27 62 → 2026-12-26 63（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8bdebd261eb1` · [字段定义](../../DATASET.md)*
