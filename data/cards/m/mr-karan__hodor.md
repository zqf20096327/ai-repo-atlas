# mr-karan/hodor

⭐ 120 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/mr-karan/hodor) · 个人维护

**给 GitHub PR/GitLab MR 提供 LLM 代理代码审查的 CLI 工具**

Hodor 以命令行/CI 形式运行：检出待审变更，向受限的 LLM 代理开放只读检查工具（git_diff、read、grep、find、ls），收集结构化审查发现并以行内评论与摘要贴回 PR/MR，或本地打印。支持 GitHub、GitLab、Gitea/Forgejo 及本地 diff 模式；可加载 AGENTS.md/CLAUDE.md 项目指令、安全 profile、优先级阈值退出码，并在 CI 中推送 Prometheus 指标与 Code Quality 报告。模型通过 provider/model-id 指定，API key 经环境变量配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多步推理代理：配备 git_diff/read/grep/find/ls 只读工具，跨文件分析代码变更
- 支持 GitHub/GitLab/Gitea/Forgejo PR 链接与本地未提交变更审查（--local）
- CI 集成：Prometheus/VictoriaMetrics 指标推送、commit status、Code Quality 报告、P0-P3 优先级退出码
- 增量审查与已修复验证：携带此前发现线程与人工评论，区分新增与未解决发现

## 适用场景

- 在 CI 流水线中自动审查每个 PR/MR 并行内评论
- push 前对本地未提交改动做一次预审
- 为安全审计单独跑一个 --profile security 的审查任务
- 在 Gitea/Forgejo 自托管平台上接入 AI 代码审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: > Agentic code reviewer for GitHub PRs, GitLab MRs, Gitea/Forgejo PRs, and local diffs.
> L5: Hodor checks out the change, gives an LLM agent confined inspection tools (`git_diff`, `read`, `grep`, `find`, `ls`)

## 星数曲线

```mermaid
xychart-beta
    title "mr-karan/hodor 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-29", "2026-12-07", "2026-12-17", "2026-12-18"]
    y-axis "stars" 115 --> 121
    line [116, 117, 118, 119, 120, 120]
```

2026-11-19 116 → 2026-12-18 120（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `180b2f6df987` · [字段定义](../../DATASET.md)*
