# luongnv89/idd

⭐ 19 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/luongnv89/idd) · [官网](http://luongnv.com/idd/) · 个人维护

**把 GitHub Issue 转为结构化工作单的开发者技能集**

IDD Stack 是 8 个公开 skill（/issue-creator、/issue-resolver、/issue-triage、/auto-pilot 等），将 GitHub issue 转为带类型与验收标准的自包含工作单，供开发者或 AI agent 执行并交付经过测试的 PR。配套 idd-lint 脚本用纯 Python 标准库做无 LLM 的规范校验，stats 子命令用 git 历史与运行日志度量方法论效果。格式为普通 GitHub markdown，声称非厂商锁定；GitHub 是唯一已实现的平台驱动。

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

- 8 个公开 skill 覆盖 issue 创建、分析、分流、解决、评审与自动循环
- /auto-pilot 支持三档合并模式与依赖感知合并门控
- idd-lint 仅依赖 Python 标准库，无 LLM 无网络，退出码 0/1 可接入 CI
- 结构化 issue 为纯 GitHub markdown，可与任意读取 issue 的工具配合

## 适用场景

- 把积压的模糊 issue 结构化并生成分流顺序
- 让 AI coding agent 直接按结构化工作单实现并提交 PR
- 在 CI 中校验分支名与提交符合 IDD 规范

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: **IDD Stack** is eight public skills that plan, structure, analyze, triage, resolve, review, and self-check GitHub 
> L128: |**Claude Code**|Load skills directly — `/issue-creator`, `/issue-resolver`|
> L135: All tracker access is concentrated behind one **platform driver** document — `docs/platform-github.md`, the operat

## 星数曲线

```mermaid
xychart-beta
    title "luongnv89/idd 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-26"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-11-27 15 → 2026-12-26 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `5dd96058e99d` · [字段定义](../../DATASET.md)*
