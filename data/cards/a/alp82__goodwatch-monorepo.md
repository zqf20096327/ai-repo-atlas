# alp82/goodwatch-monorepo

⭐ 51 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/alp82/goodwatch-monorepo) · [官网](https://goodwatch.app/) · 个人维护

**面向影迷的影视发现与流媒体查找站，含 AI 接入**

一个影视发现 Web 应用：把 IMDb、烂番茄、Metacritic、TMDB 评分合成单一分数，覆盖 139 国 325 个流媒体服务的可看渠道，基于用户评分生成口味指纹并给出匹配度，支持心情式搜索、1.5M 片库筛选、单季评分网格、片单追踪与流媒体上线提醒，并支持从其他应用导入观看历史。仓库为 monorepo，含 Remix Web 应用、搜索服务（含 /mcp 端点）、Windmill 数据管道与 Qdrant/MongoDB/CrateDB 等数据组件；提供 npm 启动开发服务器的步骤，完整基础设施需另见服务器指南，且自述搭建指南已过时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- IMDb/烂番茄/Metacritic/TMDB 合成单一评分，各占一半权重
- 口味指纹：每部作品按 74 个属性分析，评分匹配度 90% 即前 1%
- 心情式自然语言搜索（如 cozy mystery with a twist）
- 提供 Discord bot（/watch、/together）与 /mcp 端点的搜索服务

## 适用场景

- 快速决定今晚看什么并确认在哪个流媒体服务上
- 根据口味找到匹配度高的影视并按心情搜索
- 追踪追剧进度并接收上线提醒

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L55: AI apps
> L145: Ask ChatGPT, Claude, and other AI apps what to start tonight, compare scores, or log the episode you just watched.
> L189: |`goodwatch-qdrant/`|Qdrant vector database for similar titles|

## 星数曲线

```mermaid
xychart-beta
    title "alp82/goodwatch-monorepo 星数(近 6 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-29", "2026-12-02"]
    y-axis "stars" 40 --> 52
    line [50, 41, 49, 50, 51, 51]
```

2026-10-30 50 → 2026-12-02 51（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `f0d54e261fa7` · [字段定义](../../DATASET.md)*
