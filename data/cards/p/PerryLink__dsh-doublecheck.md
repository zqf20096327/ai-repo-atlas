# PerryLink/dsh-doublecheck

⭐ 63 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/dsh-doublecheck) · [官网](https://www.npmjs.com/package/dsh-doublecheck) · 个人维护 · 中文 README

**DeepSeek Harness 的交付质量门禁插件包：用证据裁决可交付/返工**

面向 DeepSeek Harness 的社区插件 bundle，包含 doublecheck-grill 与 doublecheck-guard 两个插件行。前者通过内置技能与工具把需求拷问成六维 spec；后者在改动、测试与交接边界注入门禁，/gate run 从持久会话日志折叠出四阶段清单（需求、测试证据、实现一致性、评审结论），给出可交付/返工裁决并生成可贴入 PR 的报告。需求与测试折叠为 0 模型调用，一致性与评审各需一个 subagent。安装依赖宿主 DeepSeek Harness（dsh CLI），通过 dsh plugin add 装入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从持久会话日志折叠证据，重放/恢复/分叉后裁决一致
- 四阶段交付门禁输出 deliverable/rework 裁决与报告（md/json）
- 双插件行覆盖 grill→design→red→green→review→verify 六阶段闭环
- 提供 strict.patch.yml 全阻断覆盖层与 GitHub Actions/SARIF 输出工具

## 适用场景

- AI agent 写完代码后用 /gate run 用证据裁决是否可交付
- 强制团队遵循先拷问需求、先红后绿的 TDD 纪律
- CI 中以退出码/SARIF 集成交付质量门禁

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: DeepSeek Harness 的交付质量门禁：两个插件行盯住同一份可重放的会话日志，把 grill → design → red → green → review → verify 的纪律闭环变成命令、工具，和一条会被写进报告的
> L40: `dsh-doublecheck` 装进来的不是一段提示词，而是两个插件行：`doublecheck-grill` 把需求拷问清楚并落成 spec，`doublecheck-guard` 在改动、测试与交接的每个边界上把关。两者读
> L42: 一次 `/gate run` 会把会话里已经发生的事实折叠成四阶段清单：需求是否逐项被确认、最近一次测试是红还是绿、每处改动是否服务于某个 spec 维度、评审结论是什么，然后给出**可交付 / 需要返工**的裁决，并写成一份可直

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-doublecheck 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-12-06", "2026-12-07"]
    y-axis "stars" 57 --> 64
    line [59, 58, 59, 60, 61, 62, 63, 63]
```

2026-11-07 59 → 2026-12-07 63（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `09ae9ac57180` · [字段定义](../../DATASET.md)*
