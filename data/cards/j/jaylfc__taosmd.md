# jaylfc/taosmd

⭐ 91 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/jaylfc/taosmd) · 个人维护

**给本地/离线 agent 的零丢失长期记忆系统**

taOSmd 是一个框架无关的本地优先 AI 记忆系统：对话先进入 append-only 零丢失归档，检索层从归档派生，逐条校验抽取事实是否有源文支撑并剔除无支撑条目；提供知识图谱与混合检索，附带 librarian 定时任务做归档压缩与编目。面向在小硬件（8 GB RAM 的树莓派、迷你 PC 等）上离线运行的 agent 用户，通过 pip 安装并按注册 agent 提供隔离索引；README 报告了 LongMemEval-S 检索 97.0% Recall@5，并披露端到端 Judge 指标曾因判分 bug 虚高、修正后为 43–51%（依 judge 而异）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零丢失 append-only 归档，逐条事实校验源文并剔除无支撑事实
- 混合检索与知识图谱，LongMemEval-S 检索 Recall@5 97.0%
- 离线运行，8 GB+ RAM 即可（Pi 4B、迷你 PC、旧笔记本），RK3588 走 NPU RKLLM 模型
- 多 agent 共存：按 agent 标签隔离索引，支持多记忆模式与工具重命名

## 适用场景

- 让 Claude Code/Cursor 等 agent 拥有可审计的长期记忆
- 离线或 air-gapped 环境下存储与检索对话记忆
- 在树莓派/迷你 PC 等低配设备上跑本地记忆层

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Framework-agnostic AI memory system. Provable, auditable memory. 97.0% Recall@5 on LongMemEval-S.**
> L9: Most memory systems pull facts out of your conversations and throw the source away. So when a fact is wrong, nothing
> L51: The agent will pull the repo, run the install, register itself, append the per-turn rules block to its own instruct

## 星数曲线

```mermaid
xychart-beta
    title "jaylfc/taosmd 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-13", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 85 --> 92
    line [86, 87, 88, 89, 90, 91, 91]
```

2026-12-02 86 → 2026-12-31 91（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `cee8f52b556d` · [字段定义](../../DATASET.md)*
