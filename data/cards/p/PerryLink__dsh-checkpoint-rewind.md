# PerryLink/dsh-checkpoint-rewind

⭐ 35 · JavaScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/PerryLink/dsh-checkpoint-rewind) · [官网](https://www.npmjs.com/package/dsh-checkpoint-rewind) · 个人维护 · 中文 README

**面向 DeepSeek Harness 的检查点与一键回滚插件**

作为 DeepSeek Harness 的社区插件（与官方无关），在每次变更工具执行前、自动间隔、手动 /checkpoint 与回退前捕获三态检查点：工作区（git stash create/commit-tree 无副作用快照，非 git 目录降级为硬链接增量 copy）、会话事件游标与插件配置。恢复按守护检查点→文件→配置→fork 子会话的固定顺序执行，原会话历史保留。需要组合 @deepseek-ai/dsh-storage 存储栈，纯 ESM 无构建步骤，支持 git/npm/tarball 三种安装通道。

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

- 三态检查点：工作区、会话游标、配置一次回滚
- git 优先快照 provider，绝不触碰工作树与提交历史
- 会话回退通过 fork 生成子会话，原会话完整保留
- 设置页检查点时间线附逐行 diff 与逐文件选择恢复

## 适用场景

- AI 编码代理改坏文件后一条命令回到第 N 步
- 试验性重构前打基线检查点，失败即回滚
- 回退会话到检查点边界但不丢失原历史

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的 rewind 能力接缝插件：每次变更前用无副作用的 git 原语捕获工作区，回退时先守护、再恢复文件、再恢复配置、最后 fork 会话——原会话历史一行不丢。
> L42: `dsh-checkpoint-rewind` 捕获一个**三态统一检查点**——工作区、会话游标与插件配置——并用一条经批准的命令恢复其中一个或全部。工作区快照优先走无副作用的 git 原语（`stash create` / `
> L96: 2. **四种捕获触发** —— 在每次变更工具执行前（`fs/write-intent`、`fs/edit-intent`、`tools/pre-execute`）、自动间隔（`autoCheckpoint`，默认每步）、手动（

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-checkpoint-rewind 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-02", "2026-12-13", "2026-12-19", "2026-12-21"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 34, 35, 35]
```

2026-11-22 33 → 2026-12-21 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6fdb4e0abe05` · [字段定义](../../DATASET.md)*
