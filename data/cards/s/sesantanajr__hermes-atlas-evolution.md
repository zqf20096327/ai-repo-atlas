# sesantanajr/hermes-atlas-evolution

⭐ 36 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/sesantanajr/hermes-atlas-evolution) · 个人维护

**Hermes Agent 的日常体检、错误学习与可撤销维护插件**

以 Hermes Agent 插件形式运行的维护工具：将重复的工具错误与同轮恢复转化为带统计验证的经验教训，按 profile 输出 0–100 演化指数，清理 MEMORY.md/USER.md 重复条目、闲置插件与技能，监控网关内存与更新后漂移，可选 root 权限的 Debian/Ubuntu apt 维护。提供 15 屏终端菜单与 Web 面板，所有自动/批准动作均记录一步撤销。仅依赖 Python 标准库，零遥测，需 Hermes Agent >= 0.23.1 与 git。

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

- 错误→恢复因果配对并生成带 %/call 或 /day 度量的 lessons
- 每日 per-profile Evolution Index（0–100）五维分解
- Assist/Auto/Manual 三档自治模式与一键撤销审计
- 跨 profile fleet 观测、离线 doctor 与更新后漂移检测

## 适用场景

- 长期运行的 Hermes Agent 出现重复工具错误需要总结经验
- 清理多个 profile 的重复记忆、闲置插件与技能
- Hermes 更新后检查漂移并保持网关健康

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: Atlas Evolution — Causal self-improvement, sub-millisecond fleet observability, and zero-conflict reversible care fo
> L55: Requires **Hermes Agent `>= 0.23.1`** (fully optimized through **`1.0.0+`**) and `git`. Plugins are loaded per prof
> L59: hermes plugins install hermes-atlas-evolution

## 星数曲线

```mermaid
xychart-beta
    title "sesantanajr/hermes-atlas-evolution 星数(近 11 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 39
    line [5, 21, 26, 32, 33, 34, 35, 36, 35, 36, 36]
```

2026-12-07 5 → 2027-01-01 36（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2c772f5520c5` · [字段定义](../../DATASET.md)*
