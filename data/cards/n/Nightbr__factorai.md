# Nightbr/factorai

⭐ 36 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Nightbr/factorai) · [官网](https://factorai.build/) · 组织维护

**以会话为单位的桌面端多 Agent 开发环境管理器**

factorai 是一个开源桌面应用，用于并行管理 `claude` 与 `codex` CLI 会话：每个会话是真实终端里的 CLI 进程，后台持续运行并以状态点与桌面通知提示阻塞等待；支持按 cron 调度的 routine 任务、项目分组、跨 `~/.claude` 与 `~/.codex` 全文检索转录、终端旁的变更/diff/提交图审计。本地运行、无遥测，凭据交给系统密钥管理器。提供 macOS/Linux/Windows 安装包，需预先登录 Claude Code 或 Codex。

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

- 并行运行多个真实 claude/codex CLI 会话，后台保活并推送桌面通知
- 按 cron 调度的 routine 后台任务，补跑关闭期间错过的运行
- 跨全部会话转录的全文搜索，直接读取 ~/.claude 与 ~/.codex，不导入复制
- 无遥测、无账号、无云服务，凭据存入系统密钥管理器

## 适用场景

- 同时跑多个 AI 编码代理并跟踪各自状态
- 给项目设置定期的依赖升级或任务分诊代理
- 集中检索和审计历史代理会话与代码变更

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Agentic Development Environment for the AI era
> L24: factorai is built the other way round: **the unit of work is a session, not a
> L68: No telemetry, no factorai account, no cloud service. factorai drives the CLIs

## 星数曲线

```mermaid
xychart-beta
    title "Nightbr/factorai 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-12", "2026-12-22", "2026-12-24"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-25 34 → 2026-12-24 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7060435ac55c` · [字段定义](../../DATASET.md)*
