# kushals256/jevcache

⭐ 25 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/kushals256/jevcache) · [官网](https://morrowcache.vercel.app) · 个人维护

**给 OpenAI 兼容 API 的本地语义缓存代理：改写问题直接复用答案**

运行在本地的 OpenAI 兼容聊天 API 代理，客户端只需改 baseURL 接入。命中路径有三种：完全相同的请求直接复用；改写过的请求由裁判模型判定意图相同后返回存储答案；agent 重试同一轮次时复用最终文本。命中失败、裁判不确定或不可用时请求照常转发到上游 provider。只缓存最终文本，tool_calls 永不存储或重放，按命名空间隔离，失败时放行到上游。提供 CLI、统计面板、Docker 镜像与 Claude Code 插件。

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

- 改写问题的语义命中：shortlist 提候选、裁判模型裁定意图是否相同
- Agent 轮次缓存：相同前文 + 改写末句可复用最终答案，tool_calls 永不重放
- 裁判后端可选：云端 Jev（需 OpenRouter key）或本地 Kev/Laya/Laya MLX/System One
- 响应头输出 HIT/MISS/BYPASS 判定与原因，带 /stats 统计面板

## 适用场景

- 为接入多个客户端的 OpenAI 兼容 API 减少重复调用
- agent 重试同一步骤时避免重复付费调用模型
- 无云端 key 环境下用本地裁判做改写命中
- 用统计面板观察缓存命中率与 token 节省

## 场景标签

 · 领域:LLM 基础设施/缓存代理

## 证据(README 行号)

> L13: MorrowCache is a local proxy for OpenAI-compatible chat APIs. Change your client's `baseURL` to it. When the same q
> L11:  Routers pick a model. MorrowCache decides whether to call one.

## 星数曲线

```mermaid
xychart-beta
    title "kushals256/jevcache 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-27"]
    y-axis "stars" 11 --> 26
    line [12, 13, 14, 16, 17, 19, 20, 21, 23, 24, 25, 25]
```

2026-11-28 12 → 2026-12-27 25（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `928cac925717` · [字段定义](../../DATASET.md)*
