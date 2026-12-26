# danbiocchi/hermes-vcc-engine

⭐ 52 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/danbiocchi/hermes-vcc-engine) · [官网](https://hermes-agent.nousresearch.com/docs/plugins/hermes-vcc-engine) · 个人维护

**Hermes Agent 插件：无 LLM 调用的毫秒级上下文压缩**

面向 Hermes Agent 的上下文压缩插件：当对话填满上下文窗口时，用固定规则直接从已记录消息复制生成摘要，替代默认的 LLM 总结步骤，保留精确的命令、退出码、错误与文件并附原文链接（[#N] 可经 session_search 检索）。实测压缩步骤约 0.055 秒，无需模型调用，输出确定性一致。要求 Hermes 0.21.7+，无依赖，通过 hermes plugins install 安装，支持 only_local_models 等可选配置，并给出基于真实本地模型会话的召回测试数据。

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

- 固定规则生成摘要，0 次 LLM 调用，压缩步骤中位数 0.055 秒
- 每条摘要行链接原始消息 id，原文由 Hermes 归档可全文检索
- only_local_models 配置：本地模型用 vcc、托管模型走默认摘要
- 运行时无网络调用、无子进程，仅用 Python 标准库

## 适用场景

- 本地或慢速模型上长会话因上下文填满而长时间停顿时加速压缩
- 需要 agent 跨多次压缩记住命令失败、错误与改动文件等事实
- 本地与托管模型混用，按模型类型分别选择压缩引擎

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: When a Hermes Agent conversation fills its context window, Hermes stops and asks your model to summarize everything
> L39: Hermes compacts by keeping the start and the recent end of the conversation and replacing the middle with a summary

## 星数曲线

```mermaid
xychart-beta
    title "danbiocchi/hermes-vcc-engine 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 30 --> 54
    line [32, 34, 35, 36, 37, 38, 39, 41, 43, 45, 48, 50, 52]
```

2026-11-27 32 → 2026-12-26 52（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `067720282929` · [字段定义](../../DATASET.md)*
