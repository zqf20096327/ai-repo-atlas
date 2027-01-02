# evilstar2016/skill-doctor

⭐ 16 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/evilstar2016/skill-doctor) · [官网](https://www.npmjs.com/package/@evilstar2025/skill-doctor) · 个人维护

**给编码 agent 用户做技能配置健康检查的本地 CLI**

skill-doctor 是运行在本地的诊断 CLI：扫描编码 agent 的技能、规则与指令配置，报告重复安装、触发词重叠、可疑指令（shell/凭证/网络）以及常驻上下文的 token 开销，并支持将 check 用作 CI 门禁。覆盖 13 个平台适配器，各平台功能覆盖与测试成熟度不同；默认检查不上传扫描内容，可选的模型分析使用用户自行配置的提供商。项目自 2026 年 12 月起处于维护模式，仅接受安全与扫描准确性修复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地扫描技能配置：重复安装、触发重叠、可疑指令、上下文 token 开销
- check 命令可作为 CI 健康门禁并生成报告
- 13 个平台适配器，含本地 UI 与安全演示项目
- 默认检查不上传扫描内容，可选模型分析用自配提供商

## 适用场景

- 排查多个项目中 agent 配置不一致的行为来源
- 对技能里的 shell/凭证/网络指令做安全审查
- 在 CI 中用 check 作为配置健康门禁
- 评估 always-on 技能与规则的上下文 token 成本

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: **A local health check for AI agent skills, rules, and instructions.** Find duplicate skills, overlapping triggers,
> L13: Agent configuration accumulates across projects and platforms. `skill-doctor` helps explain inconsistent behavior b
> L42: The focus is diagnosis of configuration already on your machine. `skill-doctor` does not distribute or install skil

## 星数曲线

```mermaid
xychart-beta
    title "evilstar2016/skill-doctor 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-03 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bc7a3e2063ed` · [字段定义](../../DATASET.md)*
