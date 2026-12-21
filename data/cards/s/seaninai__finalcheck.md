# seaninai/finalcheck

⭐ 6 · JavaScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/seaninai/finalcheck) · [官网](https://finalcheck.app) · 个人维护 · 中文 README

**给 AI 写的代码做交付前 11 维静态体检的工具**

由桌面应用（Electron/Windows）与 CLI 引擎组成的代码审查工具：对 AI 生成的代码按安全与隐私、供应链与许可、可维护性、可测试性、健壮性、性能、可观测性等 11 个维度做静态审计，结论附 file:line 证据，输出评分卡与问题工单。按 L1 个人/L2 有用户/L3 公司三档执行门槛，给出 pass/fix/block/cannot accept 判定。默认静态不运行被审项目的测试，--run-tests 需显式开启；npm 包目前是占位符，真实 CLI 需从仓库源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 维审计维度，结论带 file:line 证据与通俗表述
- L1/L2/L3 三级交付门槛与四类判定（pass/fix/block/cannot accept）
- 内置 agent 运行时：DAG 工作流、受限脚本 DSL、对抗性验证与断点续跑
- CLI 审计支持 --json、--tier 与基线对比（--fail-on new）

## 适用场景

- AI 写完代码后交付前做一轮安全与质量体检
- 个人或团队按分级门槛决定 AI 代码能否上线
- 在安装第三方依赖前跑下载门禁检查供应链与许可

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L39: |**Engine**|CLI (`node bin/finalcheck.js audit <dir>`)|Static gates (secrets, dependencies, risky patterns, auth ma
> L40: |**Agent runtime**|Built into the desktop app|DAG workflows **and** a restricted-script DSL, adversarial verificati
> L84: The audit is **static by default**: it does not run the audited project's test suite or quality commands, and Q1/Q2

## 星数曲线

```mermaid
xychart-beta
    title "seaninai/finalcheck 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-06", "2026-12-21"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-11-30 4 → 2026-12-21 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `710ee08c1bea` · [字段定义](../../DATASET.md)*
