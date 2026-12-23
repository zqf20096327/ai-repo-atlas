# Qingxuan365/oneAI

⭐ 22 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Qingxuan365/oneAI) · 个人维护 · 中文 README

**在持久终端并排运行多个 AI 编码 CLI 的 Windows 桌面工作台**

基于 Electron 31 的 Windows 桌面应用，把 Codex、Claude Code、Kimi Code、OpenCode 等九个 AI 编码 CLI 集中在一个窗口的持久终端（xterm.js + Windows ConPTY）中运行，按项目文件夹分组任务，支持多账号并行、配额/用量统计、Git worktree 并行 agent、会话历史恢复、文件预览、截图标注与学习统计。AI CLI 本体不打包，需用户自行安装并加入 PATH。仅支持 Windows 10/11 x64。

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

- 九个 CLI 并行运行于持久终端，切换任务不中断会话
- 多账号管理：账号仅为配置目录加环境变量，应用不读取凭据
- 从本地会话文件读取 token/费用/配额并生成统计仪表盘
- Git worktree 隔离的多 agent 并行编辑与回合并

## 适用场景

- 同时使用多个 AI 编码 CLI 并管理各账号配额
- 在同一仓库用多个 agent 并行开发再合并
- 集中查看任务状态、会话历史与用量报表

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: OneAI runs Codex, Claude Code, Kimi Code, OpenCode and other AI coding CLIs side by side, each in its own real term
> L41: OneAI supports nine CLIs. At startup it looks up their commands on your `PATH` and offers the ones it finds. The li
> L64: OneAI currently runs on **Windows 10 / 11 (x64)**, because it relies on the Windows ConPTY API. The AI CLIs themsel

## 星数曲线

```mermaid
xychart-beta
    title "Qingxuan365/oneAI 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 14 --> 24
    line [15, 16, 18, 19, 21, 22, 23, 22, 23, 22]
```

2026-11-24 15 → 2026-12-23 22（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `12b2568a9b01` · [字段定义](../../DATASET.md)*
