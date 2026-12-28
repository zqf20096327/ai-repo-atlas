# PerryLink/dsh-claude-move

⭐ 38 · JavaScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-claude-move) · [官网](https://www.npmjs.com/package/dsh-claude-move) · 组织维护 · 中文 README

**DSH 迁移插件：将四家代理的历史会话导入为可续聊会话**

运行在 DeepSeek Harness（DSH）中的迁移插件，扫描本地 Claude Code、Codex、OpenCode 与 Hermes 四个代理的会话记录、记忆片段、技能定义及项目指令，导入为可直接续聊的 DSH 会话。安全机制包括只读复制（不修改源目录）、默认显式审批（requireApproval）与 move.json 幂等账本防止重复导入，并提供斜杠命令、代理工具与 Web 浮动面板三种入口。自 2026-10-05 起功能冻结，2026-12-20 至 2027-06-18 为 180 天日落窗口，期间仅发布兼容性与缺陷修复，新功能收拢至 dsh-session-sync。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四源（Claude Code/Codex/OpenCode/Hermes）统一探测与导入
- 只读复制 + 显式审批 + move.json 幂等账本三项安全原则
- 导入后 /resume-claude 可接续上下文继续开发
- 提供斜杠命令、代理可调用工具与 Web 浮动迁移面板

## 适用场景

- 从其他代理切换到 DSH 时批量搬运历史会话与记忆
- 多仓库协作场景按原项目分目录隔离导入
- 重复运行迁移时自动跳过已导入条目

## 场景标签

 · 领域:开发工具/代理会话迁移

## 证据(README 行号)

> L17: `dsh-claude-move` 是运行在 DeepSeek Harness（DSH）中的迁移插件，支持从 Claude Code、Codex、OpenCode 与 Hermes 四个本地代理来源扫描并导入历史会话记录、记忆片段
> L9: > 维护与日落窗口说明：`dsh-claude-move` 自 `2026-10-05` 起进入功能冻结期，并于 `2026-12-20` 至 `2027-06-18`（180 天迁移窗口）处于定期日落阶段（Timed-Sunset

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-claude-move 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-10", "2026-12-28"]
    y-axis "stars" 35 --> 39
    line [36, 38, 37, 38]
```

2026-11-29 36 → 2026-12-28 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `a39a998ab579` · [字段定义](../../DATASET.md)*
