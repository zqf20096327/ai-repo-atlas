# danbiocchi/hermes-vcc-engine

⭐ 36 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/danbiocchi/hermes-vcc-engine) · [官网](https://hermes-agent.nousresearch.com/docs/plugins/hermes-vcc-engine) · 个人维护

**Hermes Agent 的无 LLM 调用即时上下文压缩插件**

面向 Hermes Agent 的上下文压缩插件：当对话超出上下文窗口时，用固定规则从已记录消息中摘录命令、退出码、错误与文件，构建带 [#N] 原文引用的压缩摘要，不调用 LLM、输出确定性可复现。作者报告本地慢模型场景下压缩耗时从约 8 分钟降至 0.055 秒，并给出 416 题机器评分的召回测试对比。依赖 Hermes 0.21.7+，自身无依赖，仅用 Python 标准库，运行时无网络调用。限制：只摘录不推理，摘要条目有上限，[#N] 链接依赖 agent 调用 session_search。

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

- 固定规则构建压缩摘要，0 次 LLM 调用，输出确定性
- 每条摘录带 [#N] 引用，可回溯到原始消息
- 仅用 Python 标准库，运行时无网络调用与子进程
- 可选 only_local_models 配置：本地模型走 VCC，托管模型走原生摘要

## 适用场景

- 本地慢模型上长会话频繁因上下文压缩而卡住
- 需要 agent 在多次压缩后仍记住命令失败与错误细节
- 云 API 快速场景下按需只对本地模型启用

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: When a Hermes Agent conversation fills its context window, Hermes stops and asks your model to summarize everything
> L21: hermes plugins install danbiocchi/hermes-vcc-engine --enable
> L29: It needs Hermes `0.21.7` or newer and has no dependencies. The tests pass on `v0.21.7`, `v0.22.2`, `v0.22.4`, `v0.2

## 星数曲线

```mermaid
xychart-beta
    title "danbiocchi/hermes-vcc-engine 星数(近 10 点)"
    x-axis ["2026-11-08", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-22", "2026-11-23", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-08"]
    y-axis "stars" 25 --> 37
    line [26, 28, 29, 30, 31, 32, 34, 35, 36, 36]
```

2026-11-08 26 → 2026-12-08 36（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `86018e0db018` · [字段定义](../../DATASET.md)*
