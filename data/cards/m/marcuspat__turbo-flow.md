# marcuspat/turbo-flow

⭐ 186 · Shell · MIT · 推送 2026-12-16 · [GitHub](https://github.com/marcuspat/turbo-flow) · [官网](https://www.turboflow.online/) · 个人维护

**AI 生成代码的规则层：跨模型 fail-closed 评审门+宪法+git 记忆**

turbo-flow（Adventure Wave Labs）v5 起定位为可放入任意仓库的治理工具包 rig-lite：仅依赖 bash，自带评审门 gate.sh（先跑确定性检查，再由不同模型家族的评审者给出 APPROVED/REVISE，fail-closed、永不自动合并、结果写入 JSONL 日志并固定到被审 SHA）、protect.sh 将门判定设为 GitHub 必需状态检查、tf 命令统一入口、加密密钥管理、worktree 隔离、git 版本化记忆与令牌用量面板。历史 v1-4 为围绕 Claude Code 与 Ruflo 的 agentic 开发环境，编排栈已于 v5.2 移除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 跨模型 fail-closed 评审门：builder 与 reviewer 必须不同模型家族，自动拒绝同族评审
- verdict 固定到被审 commit SHA，新提交使 PR 重新变为未门控
- 轮次上限（GATE_ROUND_CAP 默认 3），超限交人工处理
- tf 单命令入口 + 9 个后台自动化任务提示包 + 加密密钥管理

## 适用场景

- 为 AI 编码 agent 产出的 PR 设置强制跨模型评审门
- 团队审计每次合并前的评审记录与仓库健康
- 并行开发时用 worktree 隔离多个 agent 写入

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: > The rules layer, packaged as a kit you drop into any repo: `rig-lite/` — a portable governance kit. It ships no h
> L24: Turbo Flow bundles no agent and no orchestrator. It names harnesses by **role**, and works with any tool that reads

## 星数曲线

```mermaid
xychart-beta
    title "marcuspat/turbo-flow 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-07", "2026-12-17"]
    y-axis "stars" 183 --> 187
    line [185, 186, 185, 184, 185, 186, 186]
```

2026-11-18 185 → 2026-12-17 186（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `97efcd21e93b` · [字段定义](../../DATASET.md)*
