# kushals256/jevcache

⭐ 25 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kushals256/jevcache) · [官网](https://morrowcache.vercel.app) · 个人维护

**面向 OpenAI 兼容 LLM API 的本地语义缓存代理**

MorrowCache 是运行在本地的 OpenAI 兼容代理，客户端把 baseURL 指向它即可。对完全相同或改写后同义的问题、以及 agent 对同一步骤的重试，先由短名单挑候选，再由 judge 模型确认意图相同后返回本地缓存答案，否则照常转发到上游 provider；tool_calls 从不存储或重放。提供命名空间隔离、流式命中、请求头命中标记、/stats 面板与 eval 套件。需 Node 22.5+；SQLite 为单进程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 短名单 + judge 模型判定意图相同才命中缓存，tool_calls 永不重放
- Judge 后端可选云端 Jev 或本地 Kev/Laya/Laya MLX/System One，本地无需 OpenRouter key
- Agent Turn Cache：对话前缀相同且最新请求同义时复用最终答案
- 响应头 X-Jevcache 标记 HIT/MISS/BYPASS 及原因，judge 故障时失败放行到上游

## 适用场景

- 为调用 LLM API 的应用降低重复与改写问题的模型调用开销
- 为 coding agent 的重试步骤复用最终回答
- 本地无云 key 环境下用本地 judge 实现改写命中

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: MorrowCache is a local proxy for OpenAI-compatible chat APIs. Change your client's `baseURL` to it. When the same q
> L11:  Routers pick a model. MorrowCache decides whether to call one.

## 星数曲线

```mermaid
xychart-beta
    title "kushals256/jevcache 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 11 --> 26
    line [12, 13, 14, 16, 17, 19, 20, 21, 23, 24, 25, 25]
```

2026-11-26 12 → 2026-12-25 25（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f187aa98e7b3` · [字段定义](../../DATASET.md)*
