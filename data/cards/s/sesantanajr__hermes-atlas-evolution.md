# sesantanajr/hermes-atlas-evolution

⭐ 34 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/sesantanajr/hermes-atlas-evolution) · 个人维护

**Hermes Agent 运维插件：自改进观测、课程沉淀与可撤销维护**

以 Hermes Agent 插件形式运行，将重复出现的工具错误量化为一句式教训（>=3 次跨会话命中、p<0.10 显著性门槛，无效教训自动退役），按 profile 计算 0-100 演化指数，检测更新后漂移，提供 fleet 视图、每日离线 doctor 检查、网关 systemd 路径修复、插件/技能清理与系统 apt 升级，全部操作带备份与一步撤销。Assist/Auto/Manual 三种模式，零依赖、零遥测、不存储对话文本。要求 Hermes Agent >=0.23.1 与 Python 3.11-3.14。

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

- 重复失败转化为量化教训（显著性测量、无效自动退役）
- 每 profile 演化指数 0-100 与 7 天差值
- 所有变更落盘前复验并记录于 decisions，一步撤销
- 零依赖（stdlib）、零网络调用、零遥测

## 适用场景

- 管理多个 Hermes profile 的健康与版本漂移
- 把 agent 重复犯的工具错误沉淀为可复用教训
- 安全地清理死插件、重复技能与重复记忆条目

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L1: Atlas Evolution — Self-improvement, fleet observability, and reversible care for Hermes Agent
> L6: Turns recurring tool errors into measured one-sentence lessons, tracks whether every profile is evolving (`0–100`), 
> L22: **Atlas Evolution** (`hermes-atlas-evolution`) observes every profile from inside Hermes without storing conversati

## 星数曲线

```mermaid
xychart-beta
    title "sesantanajr/hermes-atlas-evolution 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-19"]
    y-axis "stars" 3 --> 36
    line [5, 21, 26, 32, 33, 34]
```

2026-12-07 5 → 2026-12-19 34（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7f9a855ccae1` · [字段定义](../../DATASET.md)*
