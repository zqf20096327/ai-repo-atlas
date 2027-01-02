# PerryLink/dsh-checkpoint-rewind

⭐ 37 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-checkpoint-rewind) · [官网](https://www.npmjs.com/package/dsh-checkpoint-rewind) · 组织维护 · 中文 README

**为 DeepSeek Harness 提供工作区/配置/会话三态检查点与一条命令回滚**

面向 DeepSeek Harness 的社区插件（与 DeepSeek 官方无关），在每次变更工具执行前自动捕获无副作用快照（优先 git 未引用对象，非 git 目录降级为增量硬链接副本），同时记录会话事件游标与配置状态；通过 /checkpoint 手动打点、定时间隔自动快照，/rewind 经确认门并先落守护检查点后按序恢复文件与配置，并用官方 Session.fork 原语分叉新子会话。需 DSH >=0.4.0-rc.1 与 Node 24/26，纯 ESM、零原生依赖，支持 Linux/macOS/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三态统一快照：工作区（git tree SHA 或增量副本）、会话游标、配置同时记录
- 四类触发时机：变更前自动捕获、定时/每步快照、手动 /checkpoint、回滚前守护检查点
- /rewind 经失败关闭确认门，支持只读预览影响范围与 --files 逐文件恢复
- Web 设置面板提供两两 diff 时间线与逐文件勾选恢复

## 适用场景

- Agent 会话内高风险改动前打检查点，改坏后一条命令回滚
- 回滚某次修改同时保留原会话历史以便重放
- 在 Web UI 时间线上对比检查点差异并只恢复部分文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L28: `dsh-checkpoint-rewind` 为 DeepSeek Harness 提供**工作区、配置与会话三态统一检查点**。每次变更工具执行前自动捕获无副作用快照（优先使用 `git stash create` / `co
> L116: - **DeepSeek Harness**：`>=0.4.0-rc.1 <0.5.0-0`（适配官方 `Session.readonlyView().fork` 与 `checkpoints` 会话投影）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-checkpoint-rewind 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-19", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 33 --> 38
    line [35, 34, 35, 36, 37, 37]
```

2026-12-03 35 → 2027-01-02 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `593999013917` · [字段定义](../../DATASET.md)*
