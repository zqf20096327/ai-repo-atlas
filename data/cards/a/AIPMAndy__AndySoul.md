# AIPMAndy/AndySoul

⭐ 119 · MIT · 推送 2026-12-29 · [GitHub](https://github.com/AIPMAndy/AndySoul) · [官网](https://github.com/AIPMAndy/AndySoul) · 个人维护 · 中文 README

**放进项目根目录的 AI 编程 Agent 规则模板，减少返工**

一份以 CLAUDE.md / AGENTS.md / .cursorrules 三种文件名分发的规则模板，放入项目根目录后被 Claude Code、Codex、Cursor 读取，约束 Agent 行为：先说计划、只改要求的部分、每步验收、不确定就问。规则来源为 9 条认知公理、马斯克 5 步工程法与 Karpathy 编码原则，另附 TEMPLATES.md 的 6 个场景模板与 EXAMPLES.md 的 5 组前后对比。通过 curl 下载即用，MIT 许可，不含脚手架与 CI/CD。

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

- 同一份内容适配 CLAUDE.md / AGENTS.md / .cursorrules 三种格式
- 附 5 组前后对比示例与 6 个场景模板
- curl 单命令下载到项目根目录即用

## 适用场景

- 用 Claude Code/Codex/Cursor 写代码时约束 AI 改动范围
- 为团队沉淀统一的 AI 编程协作规则
- 给正式功能与生产系统的项目配置谨慎型规则

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L13: > **TL;DR｜一句话**：AndySoul 是 AI酋长Andy 开源的 CLAUDE.md / AGENTS.md / .cursorrules 规则模板。适合用 Claude Code、Codex、Cursor 写代码的
> L17: **在找 CLAUDE.md / AGENTS.md 规则模板？** AndySoul 是一份可以直接放进项目根目录的规则文件。Claude Code 读 `CLAUDE.md`，Codex 读 `AGENTS.md`，Curso

## 星数曲线

```mermaid
xychart-beta
    title "AIPMAndy/AndySoul 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-12", "2026-12-31", "2027-01-01"]
    y-axis "stars" 114 --> 120
    line [115, 116, 118, 119, 119]
```

2026-12-03 115 → 2027-01-01 119（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `450551712a01` · [字段定义](../../DATASET.md)*
