# PerryLink/dsh-doublecheck

⭐ 64 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-doublecheck) · [官网](https://www.npmjs.com/package/dsh-doublecheck) · 个人维护 · 中文 README

**给 DeepSeek Harness 加四阶段交付门禁的插件**

面向 DeepSeek Harness 的社区插件，由 grill 与 guard 两行组成，从持久会话日志重放折叠纪律证据，执行需求拷问、红/绿测试证据、实现一致性与评审结论四阶段门禁，输出 deliverable/rework 裁决。生成可贴入 PR 的 gate-report.md 与供 CI 消费的 JSON/SARIF 报告。零外联、声明只读评审沙箱；依赖 DSH >=0.3.0-rc.4 <0.5.0-0 与 Node 24.x，前两个阶段零模型调用。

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

- 四阶段交付门禁输出 deliverable/rework 裁决，任一红灯即判 rework
- 从持久会话日志重放折叠证据，恢复/分叉会话结果一致
- CI 可消费的 gate-report.json 并可转 SARIF 2.1.0
- 零外联、只读评审沙箱、落盘前密钥脱敏

## 适用场景

- AI agent 交付前强制核验需求与测试证据
- CI 流水线中以退出码和 SARIF 阻断返工
- 重放历史会话日志生成审计安全的门禁报告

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
    x-axis ["2026-11-28", "2026-12-06", "2026-12-27"]
    y-axis "stars" 61 --> 64
    line [62, 63, 63]
```

2026-11-28 62 → 2026-12-27 63（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `26097f49a4de` · [字段定义](../../DATASET.md)*
