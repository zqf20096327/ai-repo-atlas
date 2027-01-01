# MajidAsghariTabrizi/free-best-router

⭐ 10 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/MajidAsghariTabrizi/free-best-router) · [官网](https://quantiviq.xyz/work/free-best-router) · 个人维护

**自托管路由网关：自动发现并路由请求到最佳免费 AI 模型**

提供单一 OpenAI 兼容端点的自托管智能路由器：启动时发现各提供商的免费模型目录并做预热健康探测，按能力、可靠性、延迟、上下文适配度对模型打分排序，将每个请求路由到当前最佳健康模型；失败时按失败类型冷却并回退（每请求最多 4 次尝试），周期性探测低采样候选。面向想让应用无需逐家配置、无手动故障转移地使用多家免费模型层的开发者。要求 Node ≥ 22，需至少配置一个免费提供商 API key，git clone 后 npm start 运行于 127.0.0.1:4098。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 OpenAI 兼容端点，兼容 openai-python/openai-node 客户端
- 启动时自动发现模型目录并预热探测，按多因子加权评分排序
- 按失败类型指数退避冷却，每请求最多 4 次回退，SSE 流式透传
- /diagnostics 端点输出当前胜者、Top 10 候选与各提供商健康状态

## 适用场景

- 让应用通过一个端点使用多家免费模型，无需逐家适配
- 免费模型频繁限流/不可用时自动回退与冷却
- 查看模型目录变化与运行时健康统计做选型参考

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Free Best Router** is an open-source, self-hosted, OpenAI-compatible intelligent router for free AI models. You p
> L31: Your application sees a single OpenAI-compatible endpoint that always returns the best answer it can from free mode
> L50: - ✅ **OpenAI-compatible** — drop-in for any `openai-python` / `openai-node` client

## 星数曲线

```mermaid
xychart-beta
    title "MajidAsghariTabrizi/free-best-router 星数(近 5 点)"
    x-axis ["2026-10-18", "2026-12-14", "2026-12-25", "2026-12-27", "2027-01-01"]
    y-axis "stars" 2 --> 12
    line [3, 10, 11, 10, 10]
```

2026-10-18 3 → 2027-01-01 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `27652e0efedd` · [字段定义](../../DATASET.md)*
