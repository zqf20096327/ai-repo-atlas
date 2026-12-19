# Green-PT/honey-for-devs

⭐ 374 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Green-PT/honey-for-devs) · [官网](https://github.com/Green-PT/honey-for-devs) · 组织维护

**给 AI 编码代理降 token 用量与 API 成本的技能+CLI**

GreenPT 出的跨工具编码技能，由三部分组成：一个让代理写更少代码与更少说明文字的技能（ lite/full/auto 强度档、安全豁免清单）；一个在模型读取前压缩命令输出的压缩器（可在 Claude Code、Codex、OpenCode 中开启）；以及 honey CLI（doctor 分析每次请求携带内容与成本、usage 报告每日用量含 CO₂e 与水耗、launch 通过本地代理在 GreenPT 模型上运行 Claude Code/Codex）。基准测试为作者自测数据，成本降幅在多轮代理循环中不成立（−1%）。MIT 许可。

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

- 技能+输出压缩器+honey CLI 三件套，均附自测基准数据
- 输出压缩器支持 Claude Code 插件、Codex/OpenCode hooks
- honey doctor 列出每次请求携带的系统提示、工具定义、MCP 调用频次与成本
- honey launch 在 127.0.0.1 起本地代理，将 Claude Code/Codex API 转译到 GreenPT 模型

## 适用场景

- 降低 Claude Code/Cursor 等编码代理的 token 消耗
- 排查编码会话中哪些请求内容占用成本
- 用自己的 API key 在 GreenPT 模型上跑 Claude Code/Codex

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Coding agents that write less and read less.** Honey by GreenPT
> L17: The skill works with **Claude (claude.ai and the API), Claude Code, Cursor, GitHub Copilot,
> L64: Most of a prompt is not tool output. `honey doctor` reads your own Claude Code sessions

## 星数曲线

```mermaid
xychart-beta
    title "Green-PT/honey-for-devs 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-19"]
    y-axis "stars" 358 --> 375
    line [360, 361, 359, 362, 364, 367, 368, 367, 368, 369, 370, 372, 373, 374, 374]
```

2026-11-20 360 → 2026-12-19 374（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9609987e21c5` · [字段定义](../../DATASET.md)*
