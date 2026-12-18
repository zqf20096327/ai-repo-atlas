# PerryLink/dsh-doublecheck

⭐ 63 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/PerryLink/dsh-doublecheck) · [官网](https://www.npmjs.com/package/dsh-doublecheck) · 个人维护 · 中文 README

**给 DeepSeek Harness 加交付质量门禁的插件**

DeepSeek Harness 的社区插件，含两条插件行：doublecheck-grill 拷问需求并落成 spec，doublecheck-guard 在改动、测试与交接边界把关。/gate run 从持久会话日志折叠出四阶段清单（需求确认、测试红/绿证据、改动↔spec 映射、评审结论），给出可交付/返工裁决并写 gate-report 报告；部分阶段（一致性检查、评审）起分叉 subagent，其余为零模型调用的确定性折叠。提供 npm/git/tarball 三种安装渠道与 CI 工具 doublecheck-gate（输出 JSON/SARIF）。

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

- grill→design→red→green→review→verify 六阶段纪律闭环，每步留可重放证据
- 四阶段交付门禁输出可交付/返工裁决与可贴入 PR 的报告
- 需求确认与测试证据折叠为 0 模型调用，重放即状态
- CI 集成：doublecheck-gate 输出 JSON/SARIF，退出码映射裁决

## 适用场景

- AI 编码会话交付前核验需求确认与测试证据
- 在 CI 中以退出码/SARIF 卡住未达标交付
- 会话恢复或分叉后重跑门禁获得一致结果

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: DeepSeek Harness 的交付质量门禁：两个插件行盯住同一份可重放的会话日志，把 grill → design → red → green → review → verify 的纪律闭环变成命令、工具，和一条会被写进报告
> L34:  社区插件，与 DeepSeek 官方无关。唯一仓库：<https://github.com/PerryLink/dsh-doublecheck>（Gitee 为镜像）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-doublecheck 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-12-06", "2026-12-18"]
    y-axis "stars" 58 --> 64
    line [59, 60, 61, 62, 63, 63]
```

2026-11-19 59 → 2026-12-18 63（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3e1be216946b` · [字段定义](../../DATASET.md)*
