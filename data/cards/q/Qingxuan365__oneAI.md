# Qingxuan365/oneAI

⭐ 22 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Qingxuan365/oneAI) · 个人维护 · 中文 README

**在 Windows 桌面并排运行多个 AI 编程 CLI 的工作台**

基于 Electron 31 的 Windows 桌面应用，把 Codex、Claude Code、Kimi Code、OpenCode 等九种 AI 编程 CLI 汇聚到一个窗口中，每个 CLI 在独立的持久终端（xterm.js + node-pty/ConPTY）内运行，切换任务时终端保持存活。提供多账号并行（仅配置目录加环境变量，不读取凭据）、配额与用量状态栏、使用分析面板、Git worktree 并行 agent、截图与文件预览等功能。仅支持 Windows 10/11 x64，AI CLI 需用户自行安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九种 CLI 并排运行于持久终端，切换任务不中断
- 多账号并行：账号即配置目录+环境变量，不读取凭据
- 状态栏显示模型、5 小时/周配额、token、成本、CPU/GPU
- Git worktree 并行 agent，可合并或丢弃分支改动

## 适用场景

- 同时使用多个 AI 编程 CLI 而不必管理一堆终端窗口
- 在多账号间切换并直观查看各账号剩余配额
- 用 Git worktree 让多个 agent 并行修改同一仓库
- 查看基于本地会话记录的 token/成本统计

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: OneAI runs Codex, Claude Code, Kimi Code, OpenCode and other AI coding CLIs side by side, each in its own real term
> L42: OneAI supports nine CLIs. At startup it looks up their commands on your `PATH` and offers the ones it finds. The li
> L65: OneAI currently runs on **Windows 10 / 11 (x64)**, because it relies on the Windows ConPTY API. The AI CLIs themsel

## 星数曲线

```mermaid
xychart-beta
    title "Qingxuan365/oneAI 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-27"]
    y-axis "stars" 17 --> 24
    line [18, 19, 21, 22, 23, 22, 23, 22, 22]
```

2026-11-28 18 → 2026-12-27 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fecc87972a29` · [字段定义](../../DATASET.md)*
