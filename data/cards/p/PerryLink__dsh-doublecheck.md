# PerryLink/dsh-doublecheck

⭐ 63 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/dsh-doublecheck) · [官网](https://www.npmjs.com/package/dsh-doublecheck) · 个人维护 · 中文 README

**DeepSeek Harness 的交付质量门禁插件：用证据裁决可交付或返工**

面向 DeepSeek Harness 的社区插件，包含 doublecheck-grill 与 doublecheck-guard 两个插件行，读取同一份持久会话日志，将 grill→design→red→green→review→verify 的纪律闭环变为命令与工具。一次 /gate run 将会话事实折叠为四阶段清单（需求拷问与测试证据为零模型调用的确定性折叠，一致性与评审各起一个分叉评审者），输出可交付/返工裁决及可贴进 PR 的报告与 CI 退出码。支持 npm/git/tarball 三种渠道安装，strict.patch.yml 提供全 block 覆盖层。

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

- 证据来自持久会话日志，重放即状态，恢复或分叉后重跑结果一致
- 四阶段门禁：需求拷问与测试证据零模型调用，警告与跳过不翻转裁决
- gate-report.json 可经 doublecheck-gate 工具转为 JSON/SARIF 供 GitHub Actions 使用
- 提供 strict.patch.yml 零配置严格覆盖层与 39 个可配置键

## 适用场景

- 交付前用 /gate run 核验需求确认、测试红绿与改动-spec 映射
- CI 中以退出码门禁 PR 的可交付状态
- 多轮会话恢复后重放得到一致的交付裁决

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c8e16412aa7f` · [字段定义](../../DATASET.md)*
