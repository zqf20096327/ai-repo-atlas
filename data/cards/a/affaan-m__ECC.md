# affaan-m/ECC

⭐ 333,097 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/affaan-m/ECC) · [官网](https://ecc.tools) · 个人维护

**为编程 agent harness 提供技能、记忆与安全的工程系统**

ECC 是面向 AI 编程 agent harness（Claude Code、Codex、Kimi Code 等）的插件化工程系统：提供 72 个专职 agent、330 个技能、99 条命令，以及 hooks、规则包、记忆与持续学习机制，并通过 AgentShield 扫描提示词、hooks、MCP 配置、权限与密钥。核心思路是将计划→测试→实现→审查→验证→记忆的流程一次性安装为 agent 的默认工作方式。通过 npm 包 ecc-universal 引导安装，或以 Claude Code 原生插件方式安装。MIT 许可，另有面向私有仓库的托管付费 GitHub App（ECC Pro）。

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

- 72 个 agent、330 个技能与 99 条命令
- AgentShield 扫描提示词、hooks、MCP 配置、权限与密钥
- 通过 npx ecc-universal 对 Claude Code/Codex/Kimi Code 多 harness 引导安装
- 流程模板：plan→test→implement→review→verify→remember→improve

## 适用场景

- 为 Claude Code 安装一套工程化技能与审查流程
- 在多个编程 agent harness 间统一安装技能与规则
- 扫描 agent 配置文件中的安全隐患
- 给团队沉淀可复用规则包与技能

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L100: Your agent can write code, but ECC gives it a coordinated engineering system and toolbox: it plans before it build
> L110: ECC is MIT-licensed open source. It works best with Claude Code today, has native Codex and Qoder plugin paths, an
> L112: Access to 72 agents, 330 skills, and 99 legacy command shims, plus hooks, rules, memory, continuous learning, and 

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e3ddb1ffc4d1` · [字段定义](../../DATASET.md)*
