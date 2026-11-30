# Silvertree2010/ApolloOffice

⭐ 52 · Rust · AGPL-3.0 · 推送 2026-11-19 · [GitHub](https://github.com/Silvertree2010/ApolloOffice) · [官网](https://office.apollonet.dev) · 个人维护

**本地运行的 AI 员工团队：把 GitHub issue 变成经验证的修复 PR**

以 Rust 单二进制运行的桌面应用，内置一条固定流水线的多个 AI worker（Scout、Guard、Vet、Hunter、Repro、Fixer、CI、Reviewer、Submit、Watcher）：复现 bug、编写带回归测试的修复、验证测试在修复前失败且修复后通过、运行项目测试并开启 PR。默认每个 PR 等待人工批准，可切换为自动提交；支持 Docker 隔离、按任务/仓库的成本统计与每日预算，提交自动携带 AI 协作声明。需 git、GitHub CLI 登录及至少一个模型提供方，处于 beta 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 固定流水线 worker：复现、修复、红绿测试证明、审查、提交 PR
- 每个 worker 可单独配置提供方：Claude Code/Codex 登录、API key 或 Ollama 本地模型
- Docker 隔离（本机或 ssh 可达机器），GitHub token 不离开本机
- Watcher 自动跟踪已开 PR 的合并请求与冲突并自行 rebase

## 适用场景

- 让仓库的 bug 报告自动转化为带回归测试的修复 PR
- 通过 API 接入错误追踪器或失败 CI 自动上报 bug
- 在订阅账号或本地模型下以低成本批量处理小功能请求

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  A small office of AI workers that turns GitHub issues into verified pull
> L38: - **A fixed pipeline** of small workers: Scout, Guard, Vet, Hunter, Repro,
> L42: - **Any provider per worker.** Claude Code or Codex with your own login, or

## 星数曲线

```mermaid
xychart-beta
    title "Silvertree2010/ApolloOffice 星数(近 13 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-29", "2026-11-30"]
    y-axis "stars" 24 --> 54
    line [30, 32, 35, 36, 40, 26, 46, 49, 50, 51, 52, 51, 52]
```

2026-10-28 30 → 2026-11-30 52（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8f5b21cc495a` · [字段定义](../../DATASET.md)*
