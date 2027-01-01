# kobelev-ai/yar

⭐ 14 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/kobelev-ai/yar) · 个人维护

**给高管用的文件夹式 AI 助理工作区，基于 Claude Code 等**

一个可克隆的文件夹工作区：inbox/ 收材料、context/ 存项目与记忆，通过 CLAUDE.md/AGENTS.md 规则让 AI 助手（Claude Code、Codex/ChatGPT Desktop、Antigravity 等）按固定流程处理任务——移动文件夹、产出结果文件并维护状态 README。提供 /setup 引导、/task、/inbox、会议转录同步（Plaud MCP 或 IMAP 兜底）、简报与迁移脚本（SHA-256 备份+回滚）。需要外部 AI 助手订阅方可使用；数据需在 Git 之外单独备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3-folder 工作区结构与基于来源的记忆规则，结果与原始材料一同保存
- 支持 Claude Code、Codex/ChatGPT Desktop、Antigravity 等多助手接入
- Plaud MCP 原生同步会议转录，附 IMAP 邮件兜底与后台轮询脚本
- 版本迁移脚本带 SHA-256 备份、冲突检查与回滚

## 适用场景

- 把供应商提案丢进 inbox，让助手比较成本、范围与期限并保存建议
- 同步会议录音转录并自动生成摘要与行动项
- 定期向助手索取项目状态简报

## 场景标签

`AI 助手` `知识库管理` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Drop materials into `inbox/`, ask your assistant for a result, and continue from
> L64: - **Claude Code:** reads `CLAUDE.md`; workflows live in `.claude/skills/<name>/SKILL.md`.
> L70: Before a live onboarding session, check: up-to-date OS/app, active assistant

## 星数曲线

```mermaid
xychart-beta
    title "kobelev-ai/yar 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `d947373d2465` · [字段定义](../../DATASET.md)*
