# danbiocchi/hermes-vcc-engine

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/danbiocchi/hermes-vcc-engine) · [官网](https://hermes-agent.nousresearch.com/docs/plugins/hermes-vcc-engine) · 个人维护

**Hermes Agent 的毫秒级上下文压缩插件，无 LLM 调用**

面向 Hermes Agent 的上下文压缩引擎插件：当对话填满上下文窗口时，用固定规则从已记录消息中直接拼装摘要（复制而非生成），保留命令、退出码、错误与文件，并以 [#N] 链接回原始消息，供 agent 通过 session_search 追溯。压缩耗时约 0.05 秒、零模型调用，同一输入输出确定。要求 Hermes 0.21.7+，无任何依赖，支持本地/托管模型分流、LLM 兜底与 /vcc 开关。局限：只引用不推理，不含决策类内容。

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

- 规则拼装摘要，无 LLM 调用，中位耗时 0.055 秒
- 每条摘要行带 [#N] 链接回原始消息，可全文检索
- 同一输入产生相同摘要，且与已存消息零矛盾（2,589 条声明核查）
- 支持仅本地模型启用、LLM 兜底与 /vcc 会话内开关

## 适用场景

- 本地慢模型跑 Hermes 长会话时消除数分钟的压缩等待
- 跨压缩保留命令失败、报错与文件改动等事实细节
- 托管模型与本地模型混用时按模型类型分流压缩策略

## 场景标签

 · 领域:LLM 基础设施/Agent 工具链

## 证据(README 行号)

> L14: When a Hermes Agent conversation fills its context window, Hermes stops and asks your model to summarize everything
> L21: hermes plugins install danbiocchi/hermes-vcc-engine --enable
> L39: Hermes compacts by keeping the start and the recent end of the conversation and replacing the middle with a summary

## 星数曲线

```mermaid
xychart-beta
    title "danbiocchi/hermes-vcc-engine 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 31 --> 51
    line [32, 34, 35, 36, 37, 38, 39, 41, 43, 45, 48, 50, 50]
```

2026-11-25 32 → 2026-12-24 50（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `1df25cf694b6` · [字段定义](../../DATASET.md)*
