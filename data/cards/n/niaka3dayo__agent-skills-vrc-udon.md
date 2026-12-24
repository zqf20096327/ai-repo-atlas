# niaka3dayo/agent-skills-vrc-udon

⭐ 389 · Shell · MIT · 推送 2026-12-12 · [GitHub](https://github.com/niaka3dayo/agent-skills-vrc-udon) · 个人维护

**教 AI 编码代理正确生成 VRChat UdonSharp 代码的技能与规则库**

面向 AI 编码代理的知识包：以 skills、规则文件与校验钩子三种形式提供 UdonSharp 编译约束、网络同步模式、SDK 版本特性表等知识，使代理在生成 C# 代码时规避运行时不支持的特性（List<T>、async/await、try/catch 等）。PostToolUse 钩子检查代理写入的每个 .cs 文件并将发现回传给代理，支持 Bash 与 PowerShell 校验器。通过 skills CLI、Claude Code 插件或 git clone 安装到 VRChat Unity 项目；不接受外部 PR，仅支持最新稳定 SDK 3.10.7。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 技能+规则+校验钩子三层结构，钩子将检查结果回传给代理
- Udon 运行时被阻断 C# 特性清单及替代写法（List<T>→DataList 等）
- 17 个 UdonSharp 代码模板与同步决策树、数据预算目标
- 支持 Claude Code 插件、skills CLI、git clone 三种安装方式

## 适用场景

- 在 VRChat Unity 项目中让 AI 代理生成符合 Udon 编译约束的代码
- 用校验钩子自动检查代理写入的 .cs 文件中的同步与网络反模式
- 查询各 VRChat SDK 版本特性引入情况做迁移参考

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L14:  Skills, rules, and validation hooks that teach AI coding agents to generate correct UdonSharp code
> L29: This repository provides AI coding agents with the knowledge to generate correct UdonSharp code from the start.
> L149: A PostToolUse hook checks every `.cs` file the agent writes or edits and reports what it finds back to the agent.

## 星数曲线

```mermaid
xychart-beta
    title "niaka3dayo/agent-skills-vrc-udon 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 367 --> 391
    line [369, 370, 371, 372, 374, 377, 378, 379, 380, 386, 387, 388, 389, 389]
```

2026-11-25 369 → 2026-12-24 389（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `e28c56581bb9` · [字段定义](../../DATASET.md)*
