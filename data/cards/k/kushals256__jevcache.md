# kushals256/jevcache

⭐ 25 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kushals256/jevcache) · [官网](https://morrowcache.vercel.app) · 个人维护

**本地语义缓存代理：为 LLM 应用复用改写问题的答案**

面向 OpenAI 兼容 chat API 的本地代理，客户端只需改 baseURL 即可接入。命中路径分两种：精确匹配，或由 judge 模型判定存储答案是否完整回答新问题；未命中或 judge 不可达时请求原样转发上游。仅存储最终文本，tool_calls 一律返回不存储，保证 agent 动作真实执行；请求按 namespace 隔离，支持流式命中与 agent 轮次缓存。要求 Node 22.5+ 与上游 API key；judge 超时则失败放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- shortlist + judge 机制：相似度仅筛选候选，由 judge 模型确认意图一致后才返回缓存答案
- tool_calls 永不存储或重放，agent 重试仅复用最终文本
- 多种 judge 后端：云 Jev（OpenRouter）与本地 Kev/Laya/Laya MLX/System One，均无需修改客户端
- 响应头披露 HIT/MISS 判定原因，附带统计面板与官方 Claude Code 插件

## 适用场景

- 为频繁重复提问的 LLM 应用降低上游调用次数
- agent 框架重试同一步骤时复用最终答案
- 本地运行 judge、不依赖云端 key 的缓存方案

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7cb5d8655264` · [字段定义](../../DATASET.md)*
