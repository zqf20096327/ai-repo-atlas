# agentsmith-tools/maintainer-agent

⭐ 107 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/agentsmith-tools/maintainer-agent) · [官网](https://agentsmith-tools.github.io/maintainer-agent/) · 个人维护

**开源仓库的无人值守 AI 维护代理：审查 PR、立 issue、按凭证合并**

以定时任务运行 Claude Code（或 Codex、Cursor、opencode）的仓库维护代理，执行 PR 审查、issue 建立与去重、tracker 审计、CI 加固、已合并分支清理及发布提示，并把结果发到 GitHub。安全机制包括：新配置默认 POST=off（所有 GitHub 写操作被拒绝）、后端 91 条拒绝动词清单、合并需七项条件与变更测试（mutation）验证凭证，Dependabot PR 走独立的依赖分类路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 POST=off 冷启动模式：只写报告不发言，观察后再开启发布
- 合并须基于变异测试验证凭证（observed/dependency/workflow/asserted 四类）
- 后端拒绝列表含 91 个写动词（git push、gh pr merge、npm publish 等）
- Dependabot PR 专用 rebase/recreate/wait/investigate 流程与 semver 自动合并策略

## 适用场景

- 让无人值守代理定时审查与合并自己维护的仓库 PR
- 在 xz-utils 类社工风险场景下约束 AI 代理的写权限
- 自动分类并跟进大量 Dependabot 依赖升级请求

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: An unattended maintainer for an open-source repository. It runs Claude Code (or
> L14: Codex, Cursor, or opencode) on a timer to review pull requests, file and place
> L16: release is owed. It posts the results to GitHub for real.

## 星数曲线

```mermaid
xychart-beta
    title "agentsmith-tools/maintainer-agent 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 115
    line [20, 54, 59, 66, 70, 77, 78, 80, 82, 83, 85, 87, 89, 90, 91, 93, 96, 97, 99, 102, 106, 107, 107]
```

2026-12-03 20 → 2027-01-02 107（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `3886aee02183` · [字段定义](../../DATASET.md)*
