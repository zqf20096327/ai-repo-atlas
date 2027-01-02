# cortexkit/magic-context

⭐ 2,757 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/cortexkit/magic-context) · [官网](https://discord.gg/DSa65w8wuf) · 组织维护 · 中文 README

**给编码 agent 提供自管理上下文与长期记忆的插件**

CortexKit 系列插件之一，定位为编码 agent 的"海马体"：后台 historian 将旧对话压缩为带重要性评分的分层摘要，夜间 dreamer agent 对照代码库校验并去重记忆，每轮自动召回相关记忆并支持跨 OpenCode、Pi、OMP 搜索记忆、历史对话与 git 历史。通过关闭宿主内置 compaction 避免 double-compress，采用 cache-stable 布局保持提示缓存有效。以 npm 包分发，npx setup 向导自动检测已装 harness 并配置；不回填安装前的会话。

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

- Capture/Consolidate/Recall 三段式记忆机制，跨 OpenCode、Pi、OMP 共享数据库
- 无 compaction 暂停的持续后台上下文管理，cache-stable 布局
- decay rendering 为确定性无 LLM 规则，自适配上下文窗口
- doctor 命令自动检测冲突插件并修复

## 适用场景

- 让编码 agent 在同一项目跨周/月保持记忆
- 消除编码 agent 的 compaction 暂停与上下文丢失
- 在多个 harness 间共享项目记忆与嵌入池

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6:  The hippocampus for coding agents, part of CortexKit.
> L35: Magic Context gives them one. It is the **hippocampus** for coding agents, the part of the brain that forms memorie
> L51: Auto-detects which harnesses you have installed (OpenCode, Pi, OMP, or any combination) and configures each one: it

## 星数曲线

```mermaid
xychart-beta
    title "cortexkit/magic-context 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2568 --> 2775
    line [2585, 2593, 2597, 2602, 2606, 2621, 2627, 2629, 2636, 2643, 2646, 2652, 2662, 2666, 2668, 2671, 2680, 2683, 2688, 2726, 2730, 2732, 2735, 2749, 2758, 2757, 2757]
```

2026-12-04 2,585 → 2027-01-02 2,757（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8ec78071989f` · [字段定义](../../DATASET.md)*
