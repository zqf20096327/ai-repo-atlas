# agentsmith-tools/maintainer-agent

⭐ 66 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/agentsmith-tools/maintainer-agent) · [官网](https://agentsmith-tools.github.io/maintainer-agent/) · 个人维护

**以 AI 代理定时维护开源仓库的无人值守系统**

在定时器上运行 Claude Code（或 Codex、Cursor、opencode）来维护开源仓库：审阅 pull request、提交与整理 issue、审计 tracker、加固 CI、清理已合并分支、提示应发版，并把结果发布到 GitHub。关键机制是以 deny 列表约束代理写入操作（默认 POST=off 先只写报告），合并须凭 mutation 验证签署的 receipt，并满足七项条件。通过 git clone 加脚本安装，当前维护 sysknife 仓库。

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

- 默认 POST=off 沙箱启动：全部 GitHub 写操作被拒绝，先读一周报告再开启
- 合并凭 mutation 验证的 receipt：删除修复后测试须变红才签署
- 生成的 deny 墙覆盖 43 个被禁命令动词（git push、cargo publish 等）
- Dependabot PR 单独处理：semver 分类并按 DEPS_AUTOMERGE 策略给下一步

## 适用场景

- 无人值守地审阅 PR、管理 issue 与分支
- 以可验证的 receipt 流程安全地自动合并 PR
- 审计并加固仓库 CI、提示应发版

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: An unattended maintainer for an open-source repository. It runs Claude Code (or
> L14: Codex, Cursor, or opencode) on a timer to review pull requests, file and place
> L15: issues, audit the tracker, harden CI, prune merged branches and say when a

## 星数曲线

```mermaid
xychart-beta
    title "agentsmith-tools/maintainer-agent 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 8 --> 71
    line [13, 19, 20, 54, 59, 66]
```

2026-11-21 13 → 2026-12-07 66（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `b56e3336b8c8` · [字段定义](../../DATASET.md)*
