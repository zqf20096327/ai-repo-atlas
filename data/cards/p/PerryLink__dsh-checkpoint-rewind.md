# PerryLink/dsh-checkpoint-rewind

⭐ 35 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-checkpoint-rewind) · [官网](https://www.npmjs.com/package/dsh-checkpoint-rewind) · 个人维护 · 中文 README

**给 DeepSeek Harness 用户的插件：变更前三态检查点与一键 /rewind 回滚**

dsh-checkpoint-rewind 是面向 DeepSeek Harness 的 dsh 插件，在每次变更工具执行前用无副作用的 git 原语（stash create/commit-tree）捕获工作区，非 git 目录降级为硬链接增量 copy 快照；同时保存会话事件游标与配置快照构成三态记录。回退按固定事务顺序执行：守护检查点、恢复文件、恢复配置、fork 出新子会话，原会话历史保留。支持手动 /checkpoint、自动间隔、逐文件选择性恢复、只读 preview 影响报告与设置页时间线 diff。依赖宿主的存储域服务持久化检查点；git 对象可能被宿主仓库 gc 清除。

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

- git 优先快照 + 非 git 目录自动降级 copy provider
- 工作区/配置/会话三态一次经批准恢复，回退前自动守护检查点
- 会话回退通过 fork 子会话实现，原会话完整历史不丢失
- 短号寻址（每会话单调、永不复用）与逐文件选择性恢复

## 适用场景

- 让 AI 代理改代码后一键回到第 N 步的工作区状态
- 误回滚后恢复到回滚前的守护检查点
- 对比两个检查点间的逐行差异再决定是否恢复
- 在非 git 目录的项目里获得增量文件快照能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的 rewind 能力接缝插件：每次变更前用无副作用的 git 原语捕获工作区，回退时先守护、再恢复文件、再恢复配置、最后 fork 会话——原会话历史一行不丢。
> L42: `dsh-checkpoint-rewind` 捕获一个**三态统一检查点**——工作区、会话游标与插件配置——并用一条经批准的命令恢复其中一个或全部。工作区快照优先走无副作用的 git 原语（`stash create` / `

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-checkpoint-rewind 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-02", "2026-12-13", "2026-12-19", "2026-12-20"]
    y-axis "stars" 31 --> 36
    line [32, 33, 34, 35, 34, 35, 35]
```

2026-11-21 32 → 2026-12-20 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4d66bf15c9f0` · [字段定义](../../DATASET.md)*
