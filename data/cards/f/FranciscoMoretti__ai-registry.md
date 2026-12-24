# FranciscoMoretti/ai-registry

⭐ 44 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/FranciscoMoretti/ai-registry) · [官网](https://ai-registry-website.vercel.app) · 个人维护

**浏览比较 Vercel AI Gateway 模型的目录网站（已停止维护）**

一个面向 AI Gateway 的模型浏览网站，以 monorepo 形式组织：Next.js 应用在运行时从 Vercel AI Gateway 拉取最新模型清单，支持浏览、比较与过滤，使用 unstable_cache 做 1 小时缓存并带构建期快照回退。通过 GatewayProvider 抽象接口扩展更多网关。需要 Node.js ≥22 与 pnpm，运行时需 AI_GATEWAY_API_KEY。项目已声明不再维护，代码仅作参考保留。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时自动拉取 Vercel AI Gateway 最新模型清单
- 支持模型浏览、比较与过滤
- GatewayProvider 抽象接口可扩展接入其他网关
- 缓存 1 小时 TTL + 构建期快照回退

## 适用场景

- 查看 Vercel AI Gateway 当前可用的模型列表
- 比较不同模型的基本信息
- 作为接入 AI 网关模型目录的参考实现

## 场景标签

 · 领域:LLM 基础设施/模型目录

## 证据(README 行号)

> L7: A model explorer website for AI gateways. Auto-fetches the latest models from Vercel AI Gateway and lets you browse,
> L44: The website fetches models on the server using `unstable_cache` (1-hour TTL, tag-based revalidation). The active ga

## 星数曲线

```mermaid
xychart-beta
    title "FranciscoMoretti/ai-registry 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-25 44 → 2026-12-24 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `57afde719225` · [字段定义](../../DATASET.md)*
