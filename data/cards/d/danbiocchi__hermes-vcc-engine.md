# danbiocchi/hermes-vcc-engine

⭐ 45 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/danbiocchi/hermes-vcc-engine) · [官网](https://hermes-agent.nousresearch.com/docs/plugins/hermes-vcc-engine) · 个人维护

**Hermes Agent 的毫秒级上下文压缩插件，无需 LLM 调用**

Hermes Agent 的上下文压缩引擎插件：当对话填满上下文窗口时，用固定规则从已记录消息中复制摘要替代模型总结，保留命令、退出码、错误与文件，每行通过 [#N] 链接回原消息。适用于本地慢模型场景，支持与 Hermes 原生 compressor 引擎切换，可配置仅在本地模型时启用。声明依赖为零、运行时无网络调用；不进行推理，仅摘录，且摘要大小有上限。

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

- 规则式摘要，压缩步骤 0.055 秒、0 次 LLM 调用，同一输入输出相同
- 每行摘要链接回原消息，agent 可经 session_search 打开原文
- 支持 only_local_models、fallback_to_llm、/vcc on|off 等运行时开关
- 基于 VCC 论文，Apache-2.0 许可，无运行时依赖

## 适用场景

- 在本地慢模型上跑 Hermes 长会话，避免每次压缩等待数分钟
- 需要 agent 在多轮压缩后仍准确记住哪些命令失败、改了哪些文件
- 云端快模型与本地模型混用时按模型自动选择压缩引擎

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: When a Hermes Agent conversation fills its context window, Hermes stops and asks your model to summarize everything
> L39: Hermes compacts by keeping the start and the recent end of the conversation and replacing the middle with a summary
> L117: - The runtime code makes no network calls and starts no subprocesses. It uses the Python standard library only, wi

## 星数曲线

```mermaid
xychart-beta
    title "danbiocchi/hermes-vcc-engine 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 29 --> 46
    line [30, 31, 32, 34, 35, 36, 37, 38, 39, 41, 43, 45]
```

2026-11-20 30 → 2026-12-19 45（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `88b3e4d1402e` · [字段定义](../../DATASET.md)*
