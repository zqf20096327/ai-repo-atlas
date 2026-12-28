# hyeonsangjeon/Repolis

⭐ 47 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/hyeonsangjeon/Repolis) · [官网](https://hyeonsangjeon.github.io/Repolis/) · 个人维护

**把公开 GitHub 仓库生成为可漫步 3D 城镇的可视化工具**

读取公开 GitHub 元数据与累计流量（访客/派生/克隆/浏览/星标），将其映射为可步行浏览的 Three.js 3D 城镇：流量决定建筑形态，仓库按主题分区，居民按日程活动。支持输入任意 GitHub 用户名或 owner/repo 即时生成城镇，提供 GitHub Pages + Actions 模板自托管、每日刷新、城市卡片与分享链接；Gitber 以自然语言搜索并导航到对应仓库。无需注册或登录，公开模式不调用上游 AI 或 realtime Workers。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 公开 GitHub 元数据与流量信号映射为建筑高度、宽度、装饰等（访客→高度、fork→宽度、星标→屋顶装饰）
- Gitber 自然语言搜索仓库并由出租车导航到结果
- ?user=<login> 无需 token 即可从任意公开账号重建城镇
- 模板支持 GitHub Actions + Pages 自托管，可选 GH_PAT enrich 流量数据

## 适用场景

- 在自己的 GitHub 个人主页展示一个可交互的 3D 作品集城镇
- 以漫步 3D 城镇的方式发现和分享开源项目
- 为单个仓库生成可分享的展览页面入口
- 回放自己的开源历史时间线（按年建设的仓库）

## 场景标签

 · 领域:开发者工具/数据可视化

## 证据(README 行号)

> L54: |Gitber searches in natural language, then drives to the result|repository discovery becomes an interaction rather 
> L90: Forks automatically infer `<owner>.github.io` as the town owner and do **not** call the upstream AI or realtime Wor
> L105: Repositories are grouped into topic districts with roads, signs, hubs, and a world map. The owner's town refreshes

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsangjeon/Repolis 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-11-29 47 → 2026-12-28 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e39d16e34345` · [字段定义](../../DATASET.md)*
