# irishabh96/phasr

⭐ 24 · TypeScript · MIT · 推送 2026-11-12 · [GitHub](https://github.com/irishabh96/phasr) · [官网](https://phasr.sh) · 个人维护

**macOS 开发者的多编码 Agent 并行工作台**

基于 Tauri 2 的 macOS 桌面应用，用隔离的 git worktree 并行运行多个编码 Agent（Claude Code、Codex、Copilot、Gemini、OpenCode），以看板组织任务队列、审批、运行与审查状态。提供终端视图、diff 审查、行内评论回传 Agent、before-review 检查命令，以及通过 gh CLI 创建 PR 或本地合并。语音输入由 whisper.cpp 在本机转录。限制：仅支持 Apple Silicon、Pre-1.0、安装包未签名，需登录 Phasr 账户同步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五款编码 Agent 并行运行，任务隔离在独立 git worktree 分支
- 看板卡片上 Allow/Deny 审批 Agent 的命令与编辑请求，支持 macOS 通知回复
- diff 审查与行内评论一键回传给 Agent，经 gh CLI 创建 PR
- 按住 fn 的本地 Whisper 语音输入，语音不出本机

## 适用场景

- 同时给多个编码 Agent 派任务并集中审查各自的改动
- 在合并前对 Agent 的产出做 diff 审查和检查命令把关
- 在本机隔离 worktree 中试验多个任务而不污染主 checkout

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Phasr is a macOS app for running Claude Code, Codex, Copilot, Gemini and OpenCode side by side. It shows every task 
> L3: **Run several coding agents at once, each on its own branch in its own git worktree, and review what they did before

## 星数曲线

```mermaid
xychart-beta
    title "irishabh96/phasr 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-13", "2026-12-25"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-26 23 → 2026-12-25 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `ff0759525705` · [字段定义](../../DATASET.md)*
