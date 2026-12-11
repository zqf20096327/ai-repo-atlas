# openreachtech/hora-core

⭐ 56 · JavaScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/openreachtech/hora-core) · [官网](https://openreach.tech/#hora) · 组织维护

**向仓库分发 Claude Code 技能与 agent 定义的工具包**

Hora Kit 的核心模块包，承载 skills 与 agents 两种定义文件，通过可执行命令把它们放置到目标仓库的 `.claude/` 目录（agents/ 与 skills/），使技能以 `/hora` 等斜杠命令方式被 Claude Code 调用。新项目不从本包手动安装，而是从 `hora-boilerplate` 等 GitHub 模板起步；本包主要面向手动装备到既有仓库的场景。支持 postinstall 钩子或 `npx --no` 一次性放置，提供 install/list/uninstall/help 四个命令，要求 Node.js 20+，拒绝符号链接路径，Apache 2.0 许可，由 Open Reach Tech Inc. 维护。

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

- 将 kit/ 目录中的 agents 与 skills 定义复制进仓库 .claude/ 目录
- install/list/uninstall/help 四个命令，可重复安装并清除上一次残留
- 通过 postinstall 钩子使 npm install 即完成装备
- 检测到符号链接时不写入不删除，返回失败退出码

## 适用场景

- 为基于 Claude Code 的仓库装备 Hora 技能
- 从非模板来源的仓库手动接入 Hora 方法
- 在共享 .claude/ 目录场景下用 --dir 安装

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: This package is the container that carries its core — the skills and agents that tool reads — to the repositories th
> L19: `kit/` is named after what it holds rather than after any one tool, so the same payload can be delivered to whichev
> L59: The kit lands in your repository's `.claude/`, the directory an agent tool reads from — `dist/agents/` at `.claude/

## 星数曲线

```mermaid
xychart-beta
    title "openreachtech/hora-core 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-11-12 56 → 2026-12-11 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `21b9be4831b4` · [字段定义](../../DATASET.md)*
