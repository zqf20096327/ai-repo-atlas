# AdamBien/airails

⭐ 76 · MIT · 推送 2026-12-06 · [GitHub](https://github.com/AdamBien/airails) · [官网](https://airails.dev) · 个人维护

**为 Java/Web 项目安装 AI agent 编码规范与技能的安装器**

airails 是一个安装器与技能集合：通过向导或 curl 脚本将技能包（skills bundles）安装到 claude、vibe、kiro、copilot、codex、goose 六种 agent 的全局或项目技能目录。技能按语言、语义、架构、技术、惯用、验收六层组合，覆盖 Java 25 CLI/MicroProfile 服务端、AWS CDK、无依赖静态 Web 与 SBCE 规范驱动流程。需 JDK 25+；无 JDK 时可下载预打包 zip 解压使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个向导命令向六种 agent 目录安装技能包，支持全局或项目级
- 技能分六层组合（语言/语义/架构/技术/惯用/验收），下层固定决策
- 覆盖 Java 25 CLI、MicroProfile、AWS CDK、静态 Web 与 SBCE 工作流
- 无 JDK 时提供按 agent 预打包的 zip 手动解压安装

## 适用场景

- 为 Java 项目配置 agent 遵循的编码与架构规范
- 将遗留企业系统迁移到 Java/Web 技术栈时提供 agent 技能
- 按 bundle 选择性安装服务端、CLI 或前端开发技能

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Home of Spec-Driven BCE (**sbce.space**) — development conventions, SKILLS.md, and AGENTS.md for building modern Jav
> L7: The `airails` wizard selects, downloads, and installs released skill bundles in one shot — globally into the home di

## 星数曲线

```mermaid
xychart-beta
    title "AdamBien/airails 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-25", "2026-11-26", "2026-12-07"]
    y-axis "stars" 58 --> 77
    line [59, 63, 64, 65, 66, 67, 69, 71, 72, 76, 76]
```

2026-11-07 59 → 2026-12-07 76（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9f68a16c65b7` · [字段定义](../../DATASET.md)*
