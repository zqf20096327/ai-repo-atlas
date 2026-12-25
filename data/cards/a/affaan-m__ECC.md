# affaan-m/ECC

⭐ 327,955 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/affaan-m/ECC) · [官网](https://ecc.tools) · 个人维护

**为 Claude Code 等 coding agent 提供技能/记忆/安全护栏的工程系统**

ECC 以 Claude Code 插件（ecc@ecc）形式安装，为 coding agent 注入一套工程化流程：计划→测试→实现→审查→验证→记忆→改进。内含 72 个专项 agent、329 个技能、99 个命令，以及 hooks、规则包、会话记忆、持续学习与 AgentShield 安全扫描（覆盖提示词、hooks、MCP 配置、权限与密钥）。主体 MIT 开源，通过 npx ecc-universal 引导安装，另有面向私有仓库的 ECC Pro 托管 GitHub App。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 2.5 天,年发版 19,412 位贡献者
- 涨星:近 1 天 **+1,474**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 89,501(19 个 release)
- 平台:— · 协议:OPENAI-API / MCP

## 能力要点

- 72 个 agent、329 个技能、99 个命令的一次性安装
- AgentShield 扫描提示词、hooks、MCP 配置、权限与密钥
- hooks 与记忆机制提供会话摘要、持续学习与上下文控制
- 支持 Claude Code、Codex、Kimi Code 引导安装及多 harness 适配器

## 适用场景

- 让 coding agent 在写代码前先规划并用测试验证改动
- 为团队统一 agent 的工程流程、规则包与安全扫描
- 在多个 coding harness 间以同一套技能与配置工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L100: Your agent can write code, but ECC gives it a coordinated engineering system and toolbox: it plans before it build
> L110: ECC is MIT-licensed open source. It works best with Claude Code today, has native Codex and Qoder plugin paths, an
> L112: Access to 72 agents, 329 skills, and 99 legacy command shims, plus hooks, rules, memory, continuous learning, and 

## 星数曲线

```mermaid
xychart-beta
    title "affaan-m/ECC 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 308965 --> 329681
    line [310691, 311272, 311800, 312415, 312927, 313777, 314898, 315700, 316539, 317077, 317659, 318626, 320351, 320998, 321464, 321940, 322515, 323115, 323631, 324276, 324660, 325016, 325621, 326249, 326746, 327410, 327955]
```

2026-11-26 310,691 → 2026-12-25 327,955（+17,264）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a325cd78dc5b` · [字段定义](../../DATASET.md)*
