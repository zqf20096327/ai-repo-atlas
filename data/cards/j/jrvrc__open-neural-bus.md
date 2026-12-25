# jrvrc/open-neural-bus

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/jrvrc/open-neural-bus) · [官网](https://jrvrc.github.io/open-neural-bus/) · 个人维护

**冻结 Transformer 的插件 ABI：热插拔 .nmod 专家匣零重训挂载**

ONB 定义了一个 256 维插件 ABI（ONB-Canon-v1），在冻结的 LLM 主干上以一个 writer 的确定性控制器挂载可移植的 .nmod 专家包：开放集余弦路由在 Slot 0 单次触发，写更新投影到结构子空间正交方向并受径向上限约束，空闲时 PPL 漂移为零。提供 `onb forge` 一键编译、`onb serve` 多轮会话服务（默认 loopback、可选 bearer 认证，无内置 TLS/RBAC），以及 5 个官方 Hugging Face 包（CAD/机器人/DevOps 等）与同家族宽度迁移。机械人实时安全仍依赖底层硬件的急停/看门狗。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 256 维开放集余弦路由，零重训热插拔专家包
- 冻结主干：0.0000% idle PPL 漂移、S_kernel 空值锁定与径向上限
- onb forge 一键编译与 onb serve 有状态多轮服务
- 5 个官方 Hugging Face 包，支持 0.5B→1.5B 同族宽度迁移

## 适用场景

- 在不改权重的前提下为冻结模型扩展 CAD/机器人/DevOps 能力
- 多个专家包并发挂载同一宿主模型并按路由互斥写入
- 通过 SQLite 策略表在线变更安全规则而不重训模型
- 在-onb-serve 会话中做多轮工具调用路由

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: **A 256d plugin ABI (`ONB-Canon-v1`) plus an N-reader / 1-writer deterministic controller for frozen LLMs.** ONB ke
> L26: ### How ONB Differs from Existing Approaches
> L118: 1. **Three-band split:** the canonical bus is `K_bus = 256`; `K_kernel = 48` structural directions are null-space 

## 星数曲线

```mermaid
xychart-beta
    title "jrvrc/open-neural-bus 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 11 --> 19
    line [12, 18]
```

2026-12-24 12 → 2026-12-25 18（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `dbb6c36d0ce1` · [字段定义](../../DATASET.md)*
