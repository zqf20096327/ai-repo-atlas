# BarendPotijk/compache

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/BarendPotijk/compache) · [官网](https://barendpotijk.github.io/compache/) · 个人维护

**为 LLM 应用降低长对话成本：按流量拟合上下文压缩与提示缓存**

一个无依赖的 Python 库（Python 3.11+，Apache-2.0），将上下文压缩与 prompt caching 作为联合决策处理：先以 record 模式记录会话的 token 规模与时间（不记录文本），再由 compache fit 基于自身流量拟合保留策略与缓存 ping 时机，生成 policy.json 后通过一行 wrap 接入已有客户端。支持聊天机器人与编码 agent 两类场景，附带成本计算器（浏览器本地读取日志）与三组基准测试结果。部分模型 API 不支持缓存标记，1 小时缓存无法在那些 API 上请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- record→fit→wrap 流程：按自身 traces 拟合保留与缓存策略
- 一行代码包装现有 SDK 客户端，支持 Anthropic/OpenAI/Google GenAI SDK、LangChain、LiteLLM、代理模式
- compache wrap 直接适配 claude/codex/opencode/gemini 等编码 agent，无需先拟合
- 成本计算器在浏览器本地运行，不上传数据

## 适用场景

- 给文档问答聊天机器人降低长对话账单成本
- 为编码 agent 的工具循环优化上下文与缓存
- 在上线前用成本计算器评估不同缓存策略的开销

## 场景标签

`聊天机器人` `编码 Agent` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L12: compache fits both decisions to your traces. For chatbots it learns what to keep between messages. For long-running
> L66: In your own app it is one line around the client you already have:

## 星数曲线

```mermaid
xychart-beta
    title "BarendPotijk/compache 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-10 3 → 2026-12-20 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `3653750e63ae` · [字段定义](../../DATASET.md)*
