# li-zijun/continuous-xuyan

⭐ 4 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/li-zijun/continuous-xuyan) · [官网](https://li-zijun.github.io/continuous-xuyan/) · 个人维护 · 中文 README

**本地优先桌面工作台：统一管理 Codex/Claude Code 等 CLI 会话**

一个 macOS 优先的本地桌面工作台，把已安装的 Codex、Antigravity、Claude Code 官方 CLI 汇聚到同一界面：原地续接原生会话（thread/resume、--resume）、在既有对话间注入上下文、双/四窗格公平对比模型并检测推理档位差异，配合 Git Worktree 隔离、快照回滚与三级权限。绑定 127.0.0.1，委托官方 CLI 进程运行，不读取凭据、无遥测。需要 Python 3.11+，macOS 生成 .app/.dmg，Linux 与浏览器模式可用。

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

- 原生会话续接：Codex thread/resume、Claude Code --resume、Antigravity session/load
- A→B 上下文注入：向既有对话发送片段且保留其完整记忆
- 双/四窗格多模型对比，含推理档位失配检测与一键对齐
- Git Worktree 冲突检查合并、一键回滚快照与三级权限

## 适用场景

- 在多个 AI 编码 CLI 之间续接历史会话而不重复开线程
- 把 A 对话的结论片段投递到已有上下文的 B 对话
- 并排对比 2-4 个模型在同一任务上的表现
- 多 agent 同时编辑同一仓库时的冲突隔离与回滚

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **One calm, local-first desktop workbench for Codex, Antigravity, and Claude Code.**
> L105: Continuous 研序 connects directly to official local CLIs you already installed and signed into. It auto-detects whic
> L137: |`backend/`|FastAPI server, execution engine, official CLI adapters, read-only history adapters, Git Worktree mana

## 星数曲线

```mermaid
xychart-beta
    title "li-zijun/continuous-xuyan 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c9b677150909` · [字段定义](../../DATASET.md)*
