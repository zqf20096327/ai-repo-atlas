# PerryLink/dsh-checkpoint-rewind

⭐ 35 · JavaScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/PerryLink/dsh-checkpoint-rewind) · [官网](https://www.npmjs.com/package/dsh-checkpoint-rewind) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供三态检查点与 /rewind 一键回滚的插件**

面向 DeepSeek Harness 的插件：在每次变更前用无副作用的 git 原语（stash create/commit-tree）捕获工作区，非 git 目录自动降级为带硬链接复用的增量 copy 快照。检查点包含工作区、会话游标与插件配置三态，恢复按守护检查点→文件→配置→fork 子会话的固定顺序执行，原会话历史不截断。提供 /rewind、/checkpoint 命令、设置页时间线与逐文件选择性恢复。需组合 @deepseek-ai/dsh-storage 存储栈；纯 ESM，无构建步骤，通过 dsh plugin 命令安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三态统一检查点：工作区、会话游标、插件配置一次记录
- git 优先快照，非 git 目录降级为硬链接复用的增量 copy
- fork 化会话回退，原会话保留完整历史
- 带逐行 diff 的检查点时间线与逐文件选择性恢复

## 适用场景

- AI 编码代理改坏文件后经批准回滚到第 N 步
- 回退会话到检查点边界而不丢失原会话历史
- 恢复误改动的插件配置状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的 rewind 能力接缝插件：每次变更前用无副作用的 git 原语捕获工作区，回退时先守护、再恢复文件、再恢复配置、最后 fork 会话——原会话历史一行不丢。
> L42: `dsh-checkpoint-rewind` 捕获一个**三态统一检查点**——工作区、会话游标与插件配置——并用一条经批准的命令恢复其中一个或全部。工作区快照优先走无副作用的 git 原语（`stash create` / `
> L34:  社区插件，与 DeepSeek 官方无关。唯一仓库：<https://github.com/PerryLink/dsh-checkpoint-rewind>（Gitee 为镜像）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-checkpoint-rewind 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-12-02", "2026-12-13", "2026-12-19"]
    y-axis "stars" 30 --> 36
    line [31, 32, 33, 34, 35, 34, 35]
```

2026-11-20 31 → 2026-12-19 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f8668ea11fb5` · [字段定义](../../DATASET.md)*
