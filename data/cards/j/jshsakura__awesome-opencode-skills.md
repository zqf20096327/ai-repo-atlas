# jshsakura/awesome-opencode-skills

⭐ 36 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/jshsakura/awesome-opencode-skills) · [官网](https://github.com/VoltAgent/awesome-codex-subagents) · 个人维护

**面向 OpenCode 用户的 Codex 子代理技能集移植清单（179+ 个）**

将 VoltAgent/awesome-codex-subagents 的 179+ 个 Codex `.toml` 子代理自动转换为 OpenCode 原生 `SKILL.md` 格式的技能集合，覆盖核心开发、语言专家、基础设施、质量与安全等 13 个类别。仓库通过与上游 1:1 同步（每周日运行的 GitHub Actions 任务 scripts/sync.py）保持更新；OpenCode 从本机指定目录自动加载技能，用户可通过 PowerShell/bash 一键安装脚本或克隆后运行 python install.py 部署全部技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 179+ 个子代理 1:1 转换为 OpenCode SKILL.md 格式
- 提供 Windows/macOS/Linux 一键安装脚本及 python install.py 方式
- GitHub Actions 每周自动同步上游 VoltAgent 仓库
- 技能按 13 个类别组织（核心开发、语言专家、基础设施、质量与安全等）

## 适用场景

- 为 OpenCode 工作流批量安装现成的专业化子代理技能
- 在开发任务中调用针对特定语言或框架的专家代理
- 跟进上游 Codex 子代理集合的持续更新

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L20: # Awesome OpenCode Skills (Codex Subagents Port)
> L23: It takes the 179+ highly specialized Codex `.toml` subagents and translates them 1:1 into the native OpenCode `SKIL
> L31: OpenCode loads skills automatically from specific directories on your machine. You can install all 179+ skills via 

## 星数曲线

```mermaid
xychart-beta
    title "jshsakura/awesome-opencode-skills 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-21"]
    y-axis "stars" 32 --> 37
    line [33, 34, 35, 36, 36]
```

2026-11-22 33 → 2026-12-21 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `05ef55421eee` · [字段定义](../../DATASET.md)*
