# Avtr99/antidote

⭐ 25 · JavaScript · MIT · 推送 2026-11-05 · [GitHub](https://github.com/Avtr99/antidote) · 个人维护

**让 AI 编码代理修根因而非打补丁的提示词技能**

antidote 是一个遵循开放 Agent Skills 标准的纯提示词技能，核心内容为 skills/antidote/SKILL.md 中的规则：要求代理在边界处做一次校验、使用正确类型/schema、删除坏路径，替代层层防御式补丁。技能自动在代理写代码或审查代码时激活，也可通过斜杠命令或自然语言调用，含 fix（单 bug）与 audit（整库）两种模式。仓库附带跨五个模型的基准测试（含方法学与复现命令 docs/benchmark.md），并为 Claude Code、Codex、Cursor、Devin、Copilot CLI 等提供各自的插件清单与安装命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯提示词技能：无脚本、无网络调用、无依赖
- fix 与 audit 两种模式（单 bug 修复 / 整库审查）
- 覆盖多个代理宿主的专用插件清单与安装路径
- 附五模型基准测试与方法学（docs/benchmark.md）

## 适用场景

- 给编码代理装上后约束其修 bug 的方式
- 对整个代码库做过度复杂化/根因审计
- 作为多代理通用的技能分发到各平台

## 场景标签

`提示工程` `代码审查` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L17: The skill prompt and its rules live in `skills/antidote/SKILL.md`. This README covers why you'd install it, the ben
> L39: This skill follows the open Agent Skills standard. It works in Claude Code, Codex, Cursor, Devin, Cline, GitHub Cop
> L162: `antidote` is a pure-prompt skill. It has no scripts, no network calls, and no dependencies. It works in any agent

## 星数曲线

```mermaid
xychart-beta
    title "Avtr99/antidote 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-24 25 → 2026-12-23 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9e67241391a0` · [字段定义](../../DATASET.md)*
