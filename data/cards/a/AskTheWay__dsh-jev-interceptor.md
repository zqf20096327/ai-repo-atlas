# AskTheWay/dsh-jev-interceptor

⭐ 22 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/AskTheWay/dsh-jev-interceptor) · 个人维护 · 中文 README

**dsh agent 的工具调用毫秒级风险分类插件**

DeepSeek Harness（dsh）的插件，在每次工具调用前用 Jev 非生成式分类模型对调用的风险、不可逆性、任务匹配与注入嫌疑做判定，高风险拒绝、中风险转人工、明确授权的可逆调用免确认；另接管 @session 快照注入的消息保留策略，按消息价值而非 FIFO 丢弃。默认 shadow 模式仅记录，失败、超时、缺凭证时全部降级为 dsh 原生行为，Web 面板提供决策日志、阈值校准建议与连接测试。通过 dsh plugin 命令安装，需 Node >= 20.3，模型接入走 OpenRouter 或 TypeSafe 预设并需对应 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每次工具调用一次 Jev 分类请求，输出类型化 choice/noul 判定与概率分布
- shadow 模式先行：记录全部决策遥测，确认后再切 enforce
- fail-closed：凭证缺失、超时、响应异常均降级为 dsh 原生行为，不扩大权限
- @session 快照按消息价值打分丢弃（noise/background/relevant/critical），替代 FIFO

## 适用场景

- 给 dsh agent 的工具调用加风险分类与自动审批门槛
- 保留 @session 引用中的报错信息而非最旧闲聊
- 通过遥测与校准回放审计 agent 的历史决策

## 场景标签

`网络安全` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L26: **What it does, in one breath:** before a tool call runs, Jev classifies its risk, irreversibility, task-fit, and i
> L42: We believe this is the **first System-1 decision plugin in the dsh ecosystem**. The full map of where decision mode
> L55: dsh plugin --profile <name> add dsh-jev-interceptor

## 星数曲线

```mermaid
xychart-beta
    title "AskTheWay/dsh-jev-interceptor 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 21 --> 37
    line [33, 34, 35, 36, 22, 22]
```

2026-11-18 33 → 2026-12-17 22（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b5043d9fdc95` · [字段定义](../../DATASET.md)*
