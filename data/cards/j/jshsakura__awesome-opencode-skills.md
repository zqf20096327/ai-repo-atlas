# jshsakura/awesome-opencode-skills

⭐ 36 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/jshsakura/awesome-opencode-skills) · [官网](https://github.com/VoltAgent/awesome-codex-subagents) · 个人维护

**给 OpenCode 用户的 176+ 开发向 Codex 子代理技能移植集**

将 VoltAgent/awesome-codex-subagents 的 176+ 个 Codex .toml 子代理 1:1 转换为 OpenCode 的 SKILL.md 格式，按核心开发、语言专家、基础设施、质量与安全等 13 个类别组织。通过 GitHub Actions 每周日自动同步上游仓库；提供 PowerShell/Shell 一键安装脚本把技能装入 OpenCode 的技能目录，也可克隆后用 Python 脚本安装，重跑安装命令即可更新。技能本身为提示词描述，针对具体开发任务由 OpenCode 加载使用。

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

- 176+ 个 Codex 子代理转换为 OpenCode SKILL.md 格式
- 13 个类别覆盖前端/后端/语言/基础设施/安全等开发任务
- GitHub Actions 每周自动同步上游仓库
- 提供 Windows/macOS/Linux 一键安装脚本与 Python 备选安装

## 适用场景

- 为 OpenCode 工作流批量装开发向技能
- 在 OpenCode 中调用针对特定语言/框架的专项代理
- 跟踪上游 Codex 子代理集合的更新

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L22: **This repository is the automated OpenCode-converted version of the original Codex Subagents.**
> L31: OpenCode loads skills automatically from specific directories on your machine. You can install all 176+ skills via 

## 星数曲线

```mermaid
xychart-beta
    title "jshsakura/awesome-opencode-skills 星数(近 7 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-20", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-14"]
    y-axis "stars" 30 --> 37
    line [31, 32, 33, 34, 35, 36, 36]
```

2026-11-15 31 → 2026-12-14 36（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `3c25d9270e2d` · [字段定义](../../DATASET.md)*
