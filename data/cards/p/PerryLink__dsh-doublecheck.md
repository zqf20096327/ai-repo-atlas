# PerryLink/dsh-doublecheck

⭐ 63 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/PerryLink/dsh-doublecheck) · [官网](https://www.npmjs.com/package/dsh-doublecheck) · 个人维护 · 中文 README

**DeepSeek Harness 交付质量门禁插件：以证据裁决可交付或返工**

面向 DeepSeek Harness 的社区插件包，含两个插件行：grill 行把需求拷问成六维 spec，guard 行在改动、测试与交接边界执行门禁。核心机制是从持久会话日志折叠证据——需求清单与测试红/绿为 0 模型调用的确定性折叠，实现一致性与评审结论各起一个分叉 subagent；四阶段清单输出可交付/返工裁决，写 gate-report.md/.json 并映射 CI 退出码。门禁强度分 remind/warn/block，需求与测试阶段无模型成本。限制：依赖宿主 DeepSeek Harness（当前核验于 dsh-v0.3.0-rc.4），不替用户写代码。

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

- grill→design→red→green→review→verify 六阶段纪律闭环，四阶段门禁输出可交付/返工裁决
- 需求与测试证据为 0 模型调用的确定性日志折叠，重放即状态
- gate-report 支持 markdown/JSON 与 GitHub Actions 退出码及 SARIF 输出
- strict.patch.yml 覆盖层以 block 强度开启全部门禁并要求覆盖率

## 适用场景

- AI 编码会话交付前核验需求确认、测试与评审证据是否齐全
- 把交付门禁裁决接入 CI/PR 流程作为状态检查
- 团队要求改动逐项映射到 spec 维度并留存可重放审计记录

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: DeepSeek Harness 的交付质量门禁：两个插件行盯住同一份可重放的会话日志，把 grill → design → red → green → review → verify 的纪律闭环变成命令、工具，和一条会被写进报告
> L94: - **需求熔炉（`doublecheck-grill`）** —— 内置的 `grill-requirements` 技能，加上面向模型的 `doublecheck_skills`、`doublecheck_spec`、`dou
> L163: |实现一致性|差异 ↔ 需求映射：每次改动都必须服务于某个 spec 维度|本地分叉评审者（结构化发现、只读工具）|一个 subagent|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-doublecheck 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-06", "2026-12-21"]
    y-axis "stars" 60 --> 64
    line [61, 62, 63, 63]
```

2026-11-22 61 → 2026-12-21 63（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c832303592b8` · [字段定义](../../DATASET.md)*
