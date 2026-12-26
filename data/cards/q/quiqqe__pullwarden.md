# quiqqe/pullwarden

⭐ 3 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/quiqqe/pullwarden) · 个人维护 · 中文 README

**在终端用现有编码 agent 审查并修复 GitHub PR 的 CLI 工具**

pullwarden 是一个终端工具，调用用户已有的编码 agent（Claude Code、OpenCode 或 Codex）审查 GitHub pull request：在具体代码行留评论、回复 review 线程、在独立 worktree 中编辑并推送修复提交，可经 launchd/systemd/Task Scheduler 定时运行。无服务器、无 GitHub App、无账号，依赖本机 gh 登录。安全模型限制 agent 写权限，规则取自 base 分支。0.1.0 早期版本，fix 会推送提交，建议先 --dry。仅支持 GitHub。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 行级评论与 finding 来源判定（PR 引入/既有/触及）三级
- fix 模式在独立 worktree 编辑、非 force 推送并回复线程
- 按仓库自选引擎：Claude Code、OpenCode 或 Codex
- 原生系统定时（launchd/systemd/cron/Task Scheduler），无常驻进程

## 适用场景

- 每天定时审查我维护仓库的新 PR 并生成晨报
- 让 agent 自动处理未解决的 review 线程并提交修复
- 把审查结果以 JSON/退出码接入脚本和 CI

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: **pullwarden** is a terminal tool that reviews GitHub pull requests with the coding agent you already use. It leave
> L58: |🧠 **Bring your own agent**|Claude Code, OpenCode or Codex, per repository, with any model they offer.|
> L167: ## 🧩 Engines

## 星数曲线

```mermaid
xychart-beta
    title "quiqqe/pullwarden 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `01c2d8fbf7fb` · [字段定义](../../DATASET.md)*
