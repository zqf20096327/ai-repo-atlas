# ellivien/ellivien-three-tier-context

⭐ 20 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ellivien/ellivien-three-tier-context) · 组织维护

**伴侣应用的 Provider 无关三级对话上下文召回与滚动摘要库**

JavaScript 参考实现：将伴侣对话线程组织为三层——近 8 条消息直发主模型、回看时由低成本 helper 从近 30 条抽取相关事实、显式全线程请求时检索截断转录，并每 30 条更新一份随窗口携带的滚动摘要。提供纯上下文选择与提示构建函数及服务端 OpenAI 示例；不含存储、向量记忆或托管服务，需接入方自行适配线程存储与认证边界。所有窗口、上限、触发条件与模型均可配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级上下文：近期直发、helper 抽取召回、显式触发全线程检索
- 每 30 条消息生成滚动摘要并随近期窗口携带
- 默认窗口、上限、触发与 helper 模型均可配置
- 无运行时依赖，复制 src/index.cjs 即可使用

## 适用场景

- 为 AI 伴侣应用控制每轮发送给主模型的上下文量
- 在长对话线程中按用户意图触发分级回看
- 用低成本 helper 模型做抽取与摘要以降低调用成本

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L23: This repository is a self-supported reference implementation. It supplies pure
> L24: context-selection and prompt-building functions plus a server-side OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "ellivien/ellivien-three-tier-context 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-22", "2026-12-24"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-12-10 18 → 2026-12-24 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `125f895684a6` · [字段定义](../../DATASET.md)*
