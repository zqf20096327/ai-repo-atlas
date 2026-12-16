# affaan-m/ECC

⭐ 323,115 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/affaan-m/ECC) · [官网](https://ecc.tools) · 个人维护

**为 Claude Code 等 AI 编码代理提供计划/测试/记忆/安全的工程化工具集**

ECC 是面向 AI 编码代理 harness 的插件式工程系统：安装后为 Claude Code、Codex 等提供 72 个代理、328 个技能、99 条命令，覆盖规划、TDD、代码评审、构建修复、安全扫描与记忆/持续学习机制，按 plan→test→implement→review→verify→remember 流程组织工作。通过 npm 包 ecc-universal 的引导式安装器或 Claude 原生插件命令安装，需 Node.js 18+ 与 Claude Code 2.1+。对 Cursor、Gemini、Zed 等其他 harness 提供能力受限的适配器。核心版本 MIT 许可，另有面向私有仓库的托管付费版 ECC Pro。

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

- 72 个代理、328 个技能、99 条命令及 hooks/rules/memory 运行时
- AgentShield 安全扫描：检查提示词、hooks、MCP 配置、权限与密钥
- 支持 Claude Code、Codex、Kimi Code 的引导式多 harness 安装向导
- 对 Cursor、OpenCode、Gemini、Zed 等提供能力受限适配器

## 适用场景

- 给 Claude Code 配置计划、测试、评审、记忆的完整工作流
- 在多个编码代理 harness 中统一安装同一套技能与命令
- 扫描代理相关配置中的提示词与密钥安全隐患

## 场景标签

`编码 Agent` `代码审查` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L109: ECC is MIT-licensed open source. It works best with Claude Code today, has native Codex and Qoder plugin paths, an
> L111: Access to 72 agents, 328 skills, and 99 legacy command shims, plus hooks, rules, memory, continuous learning, and 
> L99: Your agent can write code, but ECC gives it a coordinated engineering system and toolbox: it plans before it builds

## 星数曲线

```mermaid
xychart-beta
    title "affaan-m/ECC 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 302746 --> 324966
    line [304597, 305414, 306420, 307226, 307786, 308286, 308911, 309590, 310691, 311272, 311800, 312415, 312927, 313777, 314898, 315700, 316539, 317077, 317659, 318626, 320351, 320998, 321464, 321940, 322515, 323115]
```

2026-11-17 304,597 → 2026-12-16 323,115（+18,518）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `90c3f9d3b4de` · [字段定义](../../DATASET.md)*
