# ychampion/ystack

⭐ 25 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ychampion/ystack) · 个人维护

**为 Claude Code 等 coding agent 提供 mods/skills 的工具包**

以 Claude Code 插件形式安装的 mods 与 skills 集合：通过 prompt-diet 按需加载技能列表、output-diet 精简构建/测试输出、context-meter 在阶段结束时生成交接摘要等方式降低每次调用的 token 消耗，并提供 model-router 分派任务、loop-breaker 中断循环、push-guard/verify/package-bouncer 等安全守卫。共 43 个 mods 与 64 个 skills，skills 可运行于 Codex、OpenCode、Antigravity、Devin。自带基于本地 14 天日志的用量统计与自动更新机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 43 个 mods + 64 个 skills，一条命令安装并自动更新
- prompt-diet 按名加载技能，示例中首个调用体积降 29%
- push-guard/verify/package-bouncer 等守卫拦截风险推送与不存在包
- skills 同时支持 Codex、OpenCode、Antigravity、Devin

## 适用场景

- 降低 Claude Code 长会话的 token 消耗
- 为 subagent 分派合适的模型与工作量
- 阻止携带 API key 的推送与幻觉包安装
- 统计自己日志中本工具可节省的用量

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L1: # ystack
> L65: `ystack-core` is the 14 mods that carry the measured savings and the guards: `ystack-stats`, `ystack-setup`, `conte
> L73: This installs all 43 mods plus the `self-learning` plugin, and on the first start the 64 skills too: `ystack-setup`

## 星数曲线

```mermaid
xychart-beta
    title "ychampion/ystack 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 26
    line [9, 10, 11, 12, 13, 14, 23, 24, 25, 25]
```

2026-12-04 9 → 2027-01-02 25（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `0522e65f915a` · [字段定义](../../DATASET.md)*
