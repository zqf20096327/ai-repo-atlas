# dspv/caprock

⭐ 68 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/dspv/caprock) · [官网](https://caprock.dev) · 个人维护

**多编码代理的统一桌面端：并排运行并跟踪成本与 PR**

开源桌面应用，把 Claude Code、Codex、OpenCode、Gemini CLI 等编码代理会话汇集到一处：每个代理独立终端标签并支持 git worktree 分屏运行，优先展示等待用户审批的权限请求，可从通知、菜单栏或手机端到端加密批准；按 API 牌价估算每个仓库花费并预警 Claude/Codex 订阅限额；Pipeline 视图跟踪每个 PR 的检查与代理花费，支持一键 Fix CI with agent。本地运行，无账号无遥测，另提供独立 daemon 与浏览器面板、Claude Code 插件、MCP 只读接口及 5 人内免费的 Teams 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多代理并排运行：终端标签、分屏、git worktree、多账号共存
- 按仓库估算成本并预警 Claude/Codex 计划限额
- PR 全程跟踪：检查状态、代理花费、一键修复 CI
- 手机/Telegram 远程批准与会话搜索（超过 30 天清理后仍可查）

## 适用场景

- 同时运行多个编码代理并统一管理审批与状态
- 监控各项目代理花费、避免撞到订阅限额
- 从手机或菜单栏远程批准代理的命令请求
- 跟踪仓库所有 PR 从代理提交到发布的过程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L154: > **TL;DR:** Caprock is a free, open-source desktop app that brings Claude Code, Codex, OpenCode and Gemini CLI se
> L159: Caprock is a free, open-source (Apache-2.0) desktop app for macOS, Windows and Linux that runs and tracks
> L7: Works with **Claude Code, Codex, OpenCode, Gemini CLI, Cursor** and more.

## 星数曲线

```mermaid
xychart-beta
    title "dspv/caprock 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 49 --> 69
    line [50, 51, 53, 54, 57, 56, 59, 63, 64, 65, 66, 67, 68, 68]
```

2026-11-24 50 → 2026-12-23 68（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `9ccb9c271d60` · [字段定义](../../DATASET.md)*
