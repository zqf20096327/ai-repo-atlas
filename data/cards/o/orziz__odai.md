# orziz/odai

⭐ 131 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/orziz/odai) · 个人维护 · 中文 README

**给 AI agent 提供通用任务治理规则：目标对齐、边界与验收**

以可安装技能（skill）形式分发的 agent 任务治理框架：约束 agent 先核实事实、在用户授权与边界内行动、以可验证结果判定完成，并规范何时提问、何时自主推进。提供治理主技能与可选编排技能（责任预设与宿主路由适配器），并通过 DeepSeek Harness（DSH）插件/Agent 包接入 DSH 环境。以 npx 安装，以 /odai 或自然语言调用；跨会话连续性依赖宿主的记忆与权限，本地连续层默认关闭。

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

- 治理技能 odai + 可选编排技能 odai-orchestration 的分层安装
- DSH Plugin/Agent 双包集成，含中文 Control Center
- 子代理只读分发（child/same-turn），控制器负责集成与交付
- 写作者（writer）等可选角色技能可单独安装

## 适用场景

- 让 Claude Code/Codex 等 agent 在授权边界内执行任务并验收交付
- 长期项目中对多 agent 任务图做有界并行编排
- 为 agent 会话配置规划/评审等责任角色与模型路由

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L63: npx skills add https://github.com/orziz/odai --skill odai
> L72: `odai-orchestration` depends on `odai` and adds responsibility presets and host routing adapters. Installing the sk
> L91: npm: odai-dsh-plugin

## 星数曲线

```mermaid
xychart-beta
    title "orziz/odai 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 130 --> 132
    line [131, 131]
```

2026-12-02 131 → 2027-01-01 131（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3bc0da8c941c` · [字段定义](../../DATASET.md)*
