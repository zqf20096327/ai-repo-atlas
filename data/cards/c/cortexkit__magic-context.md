# cortexkit/magic-context

⭐ 2,726 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/cortexkit/magic-context) · [官网](https://discord.gg/DSa65w8wuf) · 组织维护

**给编码 agent 提供自管理上下文与跨会话长期记忆的插件**

Magic Context 是 CortexKit 系列中的插件，面向 OpenCode、Pi、OMP 等编码 agent 宿主：由后台 historian 将旧历史压缩为带重要性评分的分层摘要，dreamer 在空闲时对照代码库校验与整理记忆，每轮回合自动召回相关记忆并支持跨会话、跨宿主检索。设计上避免宿主内置 compaction 停顿，采用缓存感知的延迟删除保持提示缓存前缀稳定。安装用 npx 向导自动检测并配置已装宿主；historian 模型为必填项，embedding 可选（默认本地 MiniLM）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台 historian 分层压缩历史，无需暂停会话做 compaction
- dreamer 夜间校验、去重、晋升重复出现的项目记忆
- 记忆与嵌入池跨 OpenCode/Pi/OMP 宿主共享
- 与宿主内置 compaction 及同类上下文插件互斥，启动时自动检测

## 适用场景

- 让编码 agent 在同一项目上跨周/月保持项目记忆
- 消除编码 agent 上下文压缩导致的停顿与信息丢失
- 用便宜或本地模型承担历史压缩，主力模型专注编码

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L35: Magic Context gives them one. It is the **hippocampus** for coding agents, the part of the brain that forms memorie
> L51: Auto-detects which harnesses you have installed (OpenCode, Pi, OMP, or any combination) and configures each one: it
> L156: - **Historian compartmentalization**: a background historian compresses old raw history into **tiered compartments

## 星数曲线

```mermaid
xychart-beta
    title "cortexkit/magic-context 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2547 --> 2742
    line [2563, 2568, 2566, 2569, 2571, 2573, 2581, 2585, 2593, 2597, 2602, 2606, 2621, 2627, 2629, 2636, 2643, 2646, 2652, 2662, 2666, 2668, 2671, 2680, 2683, 2688, 2726]
```

2026-11-26 2,563 → 2026-12-25 2,726（+163）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0f408cacce93` · [字段定义](../../DATASET.md)*
