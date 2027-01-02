# danbiocchi/hermes-vcc-engine

⭐ 66 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/danbiocchi/hermes-vcc-engine) · [官网](https://hermes-agent.nousresearch.com/docs/plugins/hermes-vcc-engine) · 个人维护

**Hermes Agent 的零 LLM 调用上下文压缩插件**

Hermes Agent 的上下文压缩引擎插件：当对话填满上下文窗口时，用固定规则直接从已记录消息复制生成摘要，不调用 LLM，保留命令、退出码、错误与文件信息，每条引用链接回原始消息 id，可通过 session_search 查看原文。支持预算、本地模型限定、空闲压缩等配置项，并可随时切回 Hermes 内置压缩。仅引用不推理，无 Key Decisions 部分；需 Hermes 0.21.7+，无依赖，运行时不发起网络调用。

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

- 规则式摘要，每次压缩 0 次 LLM 调用，同输入同输出
- 保留命令、退出码、错误与文件，[#N] 链接回原消息
- 支持 only_local_models 仅本地模型启用、fallback_to_llm 回退
- 运行时仅用 Python 标准库，无网络调用与遥测

## 适用场景

- 本地慢模型跑 Hermes 长会话时消除压缩等待
- 压缩后仍需记住哪些命令失败、改了哪些文件
- 托管模型走内置摘要、本地模型走 VCC 的混合配置

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: When a Hermes Agent conversation fills its context window, Hermes stops and asks your model to summarize everything
> L25: Restart Hermes: on Hermes v1.0 and later that is the gateway, where every session runs (the CLI, the TUI, the Webap
> L39: Hermes compacts by keeping the start and the recent end of the conversation and replacing the middle with a summary

## 星数曲线

```mermaid
xychart-beta
    title "danbiocchi/hermes-vcc-engine 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 32 --> 69
    line [35, 36, 37, 38, 39, 41, 43, 45, 48, 50, 52, 55, 60, 62, 66, 66]
```

2026-12-03 35 → 2027-01-02 66（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `eff99445da0a` · [字段定义](../../DATASET.md)*
