# affaan-m/ECC

⭐ 332,660 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/affaan-m/ECC) · [官网](https://ecc.tools) · 个人维护

**为 Claude Code 等 coding agent 提供技能/记忆/安全扫描的开发工具**

ECC 是一个以 MIT 许可发布的 agent harness 扩展系统：为 Claude Code 等编码智能体提供 72 个专职 agent、329 个技能、99 个命令入口，以及 hooks、规则包、记忆与持续学习机制和 AgentShield 安全扫描（覆盖 prompt、hooks、MCP 配置、secrets 等）。工作流为 plan→test→implement→review→verify→remember→improve。安装走 npm 包 ecc-universal 引导向导或 Claude 原生 /plugin 命令，需 Node.js 18+、Git 与 Claude Code 2.1+。开源版免费；ECC Pro 为私有仓库的托管 GitHub App（每席位每月 $19 起），同一维护者随七个 harness 周更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.5 天,年发版 19,412 位贡献者
- 涨星:近 1 天 **+1,474**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 89,501(19 个 release)
- 平台:— · 协议:OPENAI-API / MCP

## 能力要点

- 72 agents、329 skills、99 commands 及 hooks/rules/memory 运行时
- AgentShield 扫描 prompt、hooks、MCP 配置、权限与 secrets
- 支持 Claude Code、Codex、Kimi Code 引导安装及十余个 harness 的适配器
- npm 包 ecc-universal 提供 guided setup、dry-run 与 doctor 命令

## 适用场景

- 给 Claude Code 安装一套计划-测试-评审-记忆的工程化工作流
- 扫描 agent 的 hooks 与 MCP 配置中的安全隐患
- 在 Claude Code、Codex、Kimi Code 多个编码智能体间统一配置 ECC

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L110: ECC is MIT-licensed open source. It works best with Claude Code today, has native Codex and Qoder plugin paths, an
> L112: Access to 72 agents, 329 skills, and 99 legacy command shims, plus hooks, rules, memory, continuous learning, and 

## 星数曲线

```mermaid
xychart-beta
    title "affaan-m/ECC 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 314004 --> 334356
    line [315700, 316539, 317077, 317659, 318626, 320351, 320998, 321464, 321940, 322515, 323115, 323631, 324276, 324660, 325016, 325621, 326249, 326746, 327410, 327955, 328742, 329557, 330287, 331672, 332169, 332660, 332660]
```

2026-12-04 315,700 → 2027-01-02 332,660（+16,960）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bfe403f82383` · [字段定义](../../DATASET.md)*
