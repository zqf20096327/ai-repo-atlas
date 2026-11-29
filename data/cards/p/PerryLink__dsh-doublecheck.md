# PerryLink/dsh-doublecheck

⭐ 62 · TypeScript · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/PerryLink/dsh-doublecheck) · [官网](https://www.npmjs.com/package/dsh-doublecheck) · 个人维护 · 中文 README

**给 DeepSeek Harness 用户的交付门禁插件：用证据裁决可交付或返工**

面向 DeepSeek Harness 的社区插件，含两个插件行：doublecheck-grill 拷问需求并落成 spec，doublecheck-guard 在改动、测试与交接边界执行门禁。/gate run 从持久会话日志折叠出四阶段清单（需求确认、测试红/绿、改动与 spec 维度映射、评审结论），给出可交付/返工裁决并写成可贴入 PR 的报告；报告只含计数、id 与裁决，发现文本先过密钥脱敏。强度分 remind/warn/block 三档，附 strict.patch.yml 全阻断覆盖层与 CI 用 doublecheck-gate CLI。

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

- 四阶段交付门禁输出可交付/返工裁决与 markdown/json 报告
- 证据取自持久会话日志，恢复或分叉后重跑结果一致
- grill→design→red→green→review→verify 六阶段纪律闭环
- doublecheck-gate CLI 输出 GitHub Actions 可用的 JSON/SARIF 与退出码映射

## 适用场景

- 代码交付前用 /gate run 核验需求、测试与评审证据
- 在 CI 中以退出码拦截未达标的交付
- 要求覆盖率低于阈值时自动给出返工建议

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
    x-axis ["2026-10-27", "2026-10-28", "2026-11-08", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-29"]
    y-axis "stars" 57 --> 63
    line [60, 59, 58, 59, 60, 61, 62, 62]
```

2026-10-27 60 → 2026-11-29 62（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `17d09f27114e` · [字段定义](../../DATASET.md)*
