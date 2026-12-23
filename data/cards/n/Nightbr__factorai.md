# Nightbr/factorai

⭐ 36 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Nightbr/factorai) · [官网](https://factorai.build/) · 个人维护

**多 agent 开发会话管理桌面应用：统一运行与审计 Claude/Codex CLI**

factorai 是一款开源桌面应用（alpha 阶段），以会话而非文件为单位组织 AI agent 开发工作：并行运行多个真实的 claude/codex CLI 终端会话，用状态点与桌面通知提示等待中的 agent，支持按 cron 定时执行保存的 prompt（routines）、跨全部转录的全文搜索（直接读取 ~/.claude 与 ~/.codex，不导入不复制）、侧边的变更/diff/提交图审计面板。无遥测、无账号、无服务器，不触碰已登录 CLI 的凭据。提供 macOS/Linux/WSL2 安装包，需已登录 Claude Code 或 Codex。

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

- 并行运行多个真实 claude/codex CLI 会话，带工作/等待/停止状态点与桌面通知
- Routines：按 cron 定时在后台运行保存的 prompt，补跑错过的计划
- 直接读取 ~/.claude 与 ~/.codex 的全文搜索，不导入不复制
- 本地私有：无遥测、无账号，关闭窗口终止其启动的全部 agent

## 适用场景

- 同时开多个 agent 会话处理不同任务，离开时靠通知得知哪个在等待
- 为每个项目设置夜间 triage、每周依赖升级等定时 agent 任务
- 随时查看 agent 正在做的改动、diff 与提交图

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Agentic Development Environment for the AI era
> L24: factorai is built the other way round: **the unit of work is a session, not a
> L30: Each session is the real `claude` or `codex` CLI in a real terminal, and keeps

## 星数曲线

```mermaid
xychart-beta
    title "Nightbr/factorai 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-12", "2026-12-22", "2026-12-23"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-24 34 → 2026-12-23 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2794026bf449` · [字段定义](../../DATASET.md)*
