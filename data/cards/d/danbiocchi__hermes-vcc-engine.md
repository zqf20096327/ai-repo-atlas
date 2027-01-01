# danbiocchi/hermes-vcc-engine

⭐ 66 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/danbiocchi/hermes-vcc-engine) · [官网](https://hermes-agent.nousresearch.com/docs/plugins/hermes-vcc-engine) · 个人维护

**为 Hermes Agent 提供无 LLM 调用的即时上下文压缩**

Hermes Agent 的插件：当会话填满上下文窗口时，用固定规则（非模型调用）在约 0.05 秒内生成中间段摘要，保留确切的命令、退出码、错误与文件，每行通过 [#N] 链回原始消息，原始消息由 Hermes 归档且可经 session_search 查看。适用于在本地或较慢模型上运行 Hermes、长会话因压缩停顿的用户；云 API 用户可通过 only_local_models 仅对本地模型启用。需 Hermes 0.21.7+，无依赖，可随时切回官方引擎。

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

- 无 LLM 调用的规则式摘要，压缩步中位数 0.055 秒
- 摘要逐条 [#N] 链回原始消息，原文可经 session_search 检索
- only_local_models 可对本地/托管模型分别使用 vcc 与官方摘要
- 运行时无网络调用、无子进程、仅用 Python 标准库

## 适用场景

- 本地模型跑 Hermes 长会话时避免每次压缩等待数分钟
- 压缩后保持命令成败、报错与改动文件的事实准确
- 托管与本地模型混用时只对本地路径启用快速压缩

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: When a Hermes Agent conversation fills its context window, Hermes stops and asks your model to summarize everything
> L29: It needs Hermes `0.21.7` or newer and has no dependencies. The tests pass on `v0.21.7`, `v0.22.2`, `v0.22.4`, `v0.2

## 星数曲线

```mermaid
xychart-beta
    title "danbiocchi/hermes-vcc-engine 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 31 --> 69
    line [34, 35, 36, 37, 38, 39, 41, 43, 45, 48, 50, 52, 55, 60, 62, 66]
```

2026-12-02 34 → 2027-01-01 66（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `ddb96fe9bc55` · [字段定义](../../DATASET.md)*
