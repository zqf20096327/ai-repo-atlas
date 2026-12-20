# PerryLink/dsh-doublecheck

⭐ 63 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-doublecheck) · [官网](https://www.npmjs.com/package/dsh-doublecheck) · 个人维护 · 中文 README

**给 DeepSeek Harness 加交付门禁的插件：证据裁决可交付/返工**

DeepSeek Harness 的社区插件（声明与 DeepSeek 官方无关），安装后提供两个插件行：doublecheck-grill 把需求拷问清楚并落成 spec，doublecheck-guard 在改动、测试与交接边界上执行门禁。核心机制是从持久会话日志折叠证据——需求确认与测试红/绿为 0 模型调用的确定性折叠，实现一致性与评审各起一个分叉评审 subagent——并按四阶段清单给出可交付/返工裁决，写出门禁报告；报告只含计数、id 与严重度，文本内容不外泄，支持 GitHub Actions JSON/SARIF 输出。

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

- 四阶段交付门禁从会话日志取证据，重放即状态，恢复/分叉后结果一致
- 需求确认与测试红/绿折叠为 0 模型调用，一致性与评审各一个 subagent
- 门禁强度分 remind/warn/block 三档，strict.patch.yml 提供全阻断覆盖层
- gate-report 支持 GitHub Actions 机器可读输出（JSON/SARIF，退出码映射裁决）

## 适用场景

- AI 编码会话交付前用 /gate run 核验需求、测试与评审证据
- 在 CI 中把门禁裁决作为状态检查拦截不合格交付
- 团队统一 grill→red→green→review 的工程纪律流程

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: DeepSeek Harness 的交付质量门禁：两个插件行盯住同一份可重放的会话日志，把 grill → design → red → green → review → verify 的纪律闭环变成命令、工具，和一条会被写进报告
> L34:  社区插件，与 DeepSeek 官方无关。唯一仓库：<https://github.com/PerryLink/dsh-doublecheck>（Gitee 为镜像）。
> L44: 一次 `/gate run` 会把会话里已经发生的事实折叠成四阶段清单：需求是否逐项被确认、最近一次测试是红还是绿、每处改动是否服务于某个 spec 维度、评审结论是什么，然后给出**可交付 / 需要返工**的裁决，并写成一份可直

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-doublecheck 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-06", "2026-12-20"]
    y-axis "stars" 59 --> 64
    line [60, 61, 62, 63, 63]
```

2026-11-21 60 → 2026-12-20 63（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7bf6e6275bb1` · [字段定义](../../DATASET.md)*
