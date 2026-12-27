# ericgandrade/agentic-sdlc

⭐ 118 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/ericgandrade/agentic-sdlc) · [官网](https://www.npmjs.com/package/agentic-sdlc-method) · 个人维护

**给用 AI 编码代理的团队：带治理与证据的 SDLC 方法**

一套 AI 原生软件交付方法，将开发流程组织为 7 个生命周期阶段，由 13 个专职 AI agent（Scrum Master 协调）执行，嵌入 4 个必须由人签字的关卡；以 23 个 Markdown 技能（skill）形式装入用户的 AI 编码工具，附若干无依赖 Node 脚本做证据校验（spec-lint、evidence、approval-check、guard 等）。按变更大小与风险分 Quick/Standard/Full 三条路径调节流程强度。安装依赖 Node 14+，无 Node 时降级为纯提示词模式（enforcement: prompt-only）。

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

## 能力要点

- 13 个专职 agent + 23 个 skill，7 阶段生命周期与 4 个人工签字
- 按变更大小/风险自动分 Quick/Standard/Full 三条路径
- 验证证据机制：先见测试失败再通过、文件指纹、reviewer 默认 NO-GO
- 配套无依赖 Node 脚本强制执行规则，并有大量自动化测试覆盖

## 适用场景

- 团队用 AI 编码代理交付功能时要求每项变更有可验证证据
- 为不同风险等级的变更匹配轻重不一的流程关卡
- 以技能包形式在多种 AI 编码工具间复用同一套流程规范

## 场景标签

`代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10:  The definitive approach to AI-native software engineering. Agent-driven, human-governed, evidence-verified. 13 spe
> L12: **A software delivery method for teams that build with AI coding agents.** Agents do the work, from the first spec 
> L30: npx agentic-sdlc-method --bundle agentic-sdlc -y

## 星数曲线

```mermaid
xychart-beta
    title "ericgandrade/agentic-sdlc 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-26", "2026-12-27"]
    y-axis "stars" 93 --> 120
    line [95, 108, 110, 113, 114, 115, 116, 117, 118, 118]
```

2026-11-28 95 → 2026-12-27 118（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `52dbfc36c4d2` · [字段定义](../../DATASET.md)*
