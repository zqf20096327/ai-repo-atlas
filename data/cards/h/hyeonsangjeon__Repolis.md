# hyeonsangjeon/Repolis

⭐ 47 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/hyeonsangjeon/Repolis) · [官网](https://hyeonsangjeon.github.io/Repolis/) · 个人维护

**把公开 GitHub 仓库变成可漫步 3D 小镇的可视化工具**

输入 GitHub 用户名、owner/repo 或仓库 URL，读取公开元数据（星标、fork、访问、克隆、活跃度）映射为建筑高度、宽度、装饰与夜景窗光，按主题分区生成可步行浏览的 3D 城镇；内置自然语言搜索 Gitber，搜索后以出租车形式开到对应仓库并展示真实仓库卡片。基于 Three.js，零构建，fork 模板后启用 GitHub Actions + Pages 即可发布自己的城镇，可选配置 GH_PAT 补充流量数据。不要求登录或 token。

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

- 流量信号（访客/fork/克隆/星标/活跃度）映射为建筑与城镇形态
- Gitber 自然语言搜索并以出租车带路到仓库卡片
- ?user=<login> 用任意公开账号重建城镇，无需 token 或登录
- 城市卡片/画廊可嵌入 profile README 并分享链接

## 适用场景

- 把自己的开源作品集展示成可交互的 3D 城镇
- 在 README 里嵌入 GitHub 城市卡片
- 为访客推荐可贡献的 good first issue 路线
- 回放仓库逐年建成的成长时间线

## 场景标签

 · 领域:开发者工具/数据可视化

## 证据(README 行号)

> L7: **Public GitHub repos become a walkable 3D town. Traffic shapes the buildings, residents live there, and Gitber driv
> L33: |Gitber searches in natural language, then drives to the result|repository discovery becomes an interaction rather 
> L69: Forks automatically infer `<owner>.github.io` as the town owner and do **not** call the upstream AI or realtime Wor

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsangjeon/Repolis 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-11-06 47 → 2026-12-06 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `026de53d74bc` · [字段定义](../../DATASET.md)*
