# hotalexnet/agent-checkpoint

⭐ 15 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/hotalexnet/agent-checkpoint) · 个人维护

**让编码 agent 在会话/机器/模型间交接工作的检查点工具**

为 Git 仓库内的编码 agent 提供本地检查点与恢复能力：save_checkpoint.py 生成带分支与 commit 记录的 Markdown 交接文件到 .agents/checkpoints/，resume_snapshot.py 读取当前交接、Git 状态与近期提交并做结构/过期/凭据校验。脚本仅需 Python 标准库，不调用模型 API、不自动总结对话。支持按 lane 分隔、每 lane 锁防冲突、30 天默认过期、常见凭据脱敏与原子写入，交接文件为普通 Markdown，可纳入正常 Git 工作流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Markdown 交接文件，跨 Codex/Claude Code/OpenCode 等工具与跨机器可用
- 脚本只用 Python 标准库，不调用模型 API
- validate 校验 frontmatter、凭据、过期与 commit，publish 原子替换并保留 .bak 备份
- per-lane 锁串行化写入，冲突时以退出码 2 拒绝发布

## 适用场景

- 在 Codex 中结束会话后由 Claude Code 接续同一仓库工作
- 在另一台机器上克隆仓库后恢复上一个 agent 的交接记录
- 多任务并行时用 lane 分隔不同交接内容

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Codex, then pick up in Claude Code, Pi, OpenCode, or any tool that reads
> L16: model API and do not summarize chats, plan tasks, or sync data.

## 星数曲线

```mermaid
xychart-beta
    title "hotalexnet/agent-checkpoint 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-01 14 → 2026-12-31 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bcf30e0667b5` · [字段定义](../../DATASET.md)*
