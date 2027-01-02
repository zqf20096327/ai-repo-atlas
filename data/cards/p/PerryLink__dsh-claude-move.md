# PerryLink/dsh-claude-move

⭐ 38 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-claude-move) · [官网](https://www.npmjs.com/package/dsh-claude-move) · 组织维护 · 中文 README

**DSH 插件：将 Claude Code 等四源会话迁移导入 DSH**

运行在 DeepSeek Harness 中的迁移插件，从 Claude Code、Codex、OpenCode 与 Hermes 四个本地代理来源只读扫描历史会话、记忆片段、技能定义与项目指令，转换为可续聊的原生 DSH 会话。提供斜杠命令、代理工具与 Web 浮动面板三种入口，采用只读复制、显式审批与 move.json 幂等账本三项安全机制。自 2026-10-05 起功能冻结，2026-12-20 至 2027-06-18 为 180 天日落窗口，期间仅发布兼容性修复，后续能力收拢至 dsh-session-sync 与 dsh-skill-graft。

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
- 只读复制与 requireApproval 显式审批，不改写源目录
- move.json 幂等账本支持重复运行与增量跳过
- 导入会话可经 /resume-claude 接续上下文继续开发

## 适用场景

- 从 Claude Code 切换到 DSH 时批量搬运历史会话与记忆
- 多仓库协作中按项目隔离导入 CLAUDE.md 与会话记录
- 迁移完成后导出归档快照供二次同步

## 场景标签

 · 领域:开发者工具/AI 代理生态

## 证据(README 行号)

> L21: `dsh-claude-move` 是运行在 DeepSeek Harness（DSH）中的迁移插件，支持从 Claude Code、Codex、OpenCode 与 Hermes 四个本地代理来源扫描并导入历史会话记录、记忆片段
> L48: - **可续聊会话重建**：将源代理的对话轨迹转换为原生 DSH 会话记录，导入后可通过 `/resume-claude` 直接接续上下文继续开发。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-claude-move 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-28", "2027-01-02"]
    y-axis "stars" 36 --> 39
    line [38, 37, 38, 38]
```

2026-12-03 38 → 2027-01-02 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `7c43715d8dc9` · [字段定义](../../DATASET.md)*
