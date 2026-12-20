# danbiocchi/hermes-vcc-engine

⭐ 45 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/danbiocchi/hermes-vcc-engine) · [官网](https://hermes-agent.nousresearch.com/docs/plugins/hermes-vcc-engine) · 个人维护

**Hermes Agent 插件：无 LLM 调用的毫秒级上下文压缩**

面向 Hermes Agent 的上下文压缩插件：当会话填满上下文窗口时，用固定规则替代 Hermes 默认的 LLM 摘要步骤，从已记录消息中摘录命令、退出码、错误与文件，每条附 [#N] 链接回原消息，摘要可复现且零模型调用。基于 VCC 论文，仅用 Python 标准库、无依赖，运行时不做网络调用。需 Hermes 0.21.7+；作者给出的实测数据来自单一用户的本地模型会话，摘要仅摘录不做推理，各列表有条数上限。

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

- 固定规则生成摘要，0 次 LLM 调用，同一输入结果确定
- 命令、退出码、错误、文件逐条保留并链接回原始消息
- 多次压缩时摘要增量合并，原消息可经 session_search 完整打开
- 支持 only_local_models 等配置，与 Hermes 自带摘要共存

## 适用场景

- 本地或慢速模型上长会话因上下文压缩卡住数分钟时提速
- 需要压缩后仍保留哪条命令失败、改过哪些文件等事实细节
- 云端快模型场景下仅对本地模型启用该引擎

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: When a Hermes Agent conversation fills its context window, Hermes stops and asks your model to summarize everything
> L21: hermes plugins install danbiocchi/hermes-vcc-engine --enable

## 星数曲线

```mermaid
xychart-beta
    title "danbiocchi/hermes-vcc-engine 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 29 --> 46
    line [30, 31, 32, 34, 35, 36, 37, 38, 39, 41, 43, 45, 45]
```

2026-11-21 30 → 2026-12-20 45（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `a0118f4cc559` · [字段定义](../../DATASET.md)*
