# openreachtech/hora-core

⭐ 56 · JavaScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/openreachtech/hora-core) · [官网](https://openreach.tech/#hora) · 组织维护

**给 Claude Code 仓库安装 Hora 规范驱动开发技能与 agent 的分发包**

Hora 是一个从规范出发、由 AI agent 逐个功能构建应用的工具集，本包是承载其核心 skills 与 agents 的 npm 容器。它通过命令行把 `kit/`（agents 与 skills 定义）复制到仓库的 `.claude/` 目录，使 `/hora`、`/hora-plan`、`/hora-build` 以斜杠命令形式可用。新项目通常经由 GitHub 模板（hora-boilerplate / hora-boilerplate-mobile）间接引入本包；包本身无可 import 内容，仅含一个可执行文件，支持 postinstall 自动安装与可重复的安装/卸载/清单/resolve 命令。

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

- 携带 agents 与 skills 定义，复制到 `.claude/` 后以斜杠命令（/hora、/hora-plan、/hora-build）调用
- postinstall 钩子使 `npm install` 即完成安装，无需手动步骤
- 可重复安装：按 `.hora/equip-core.json` 记录先移除旧条目再复制新内容
- 拒绝符号链接目标以防止误写/误删，校验失败时以失败退出码结束

## 适用场景

- 给现有仓库接入 Hora 的规范驱动开发技能
- 维护基于 hora-boilerplate 模板创建的项目
- 统一管理多个仓库中的 hora kit 版本与安装记录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Hora builds an application from its spec, one feature at a time, through an AI agent tool.
> L19: `kit/` is named after what it holds rather than after any one tool, so the same payload can be delivered to whichev
> L59: The kit lands in your repository's `.claude/`, the directory an agent tool reads from — `dist/agents/` at `.claude/

## 星数曲线

```mermaid
xychart-beta
    title "openreachtech/hora-core 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-11-25 56 → 2026-12-24 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `65902e259409` · [字段定义](../../DATASET.md)*
