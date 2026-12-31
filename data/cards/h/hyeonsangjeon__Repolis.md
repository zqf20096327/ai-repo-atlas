# hyeonsangjeon/Repolis

⭐ 47 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/hyeonsangjeon/Repolis) · [官网](https://hyeonsangjeon.github.io/Repolis/) · 个人维护

**把公开 GitHub 仓库变成可漫游 3D 小镇的展示模板**

输入 GitHub 用户名或仓库地址，将公开元数据（访客、浏览、克隆、fork、star、近期活动）映射为可漫游的 Three.js 三维小镇：建筑高度对应访客数、屋顶装饰对应 star 等；按主题分区设道路与标识，居民角色在街区中按日常例程活动，Gitber 支持自然语言搜索并驾车导航到结果。通过 GitHub Pages 模板部署，启用 Actions 每日刷新数据，无需注册或构建。公共 API 模式下无流量数据时以 star、fork、更新时间投影。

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

- 公开仓库元数据到 3D 城市建筑的确定性映射（访客→高度、fork→地块、star→屋顶装饰等）
- Gitber 自然语言搜索并导航到目标仓库
- ?user=<login> 无需 token/fork 即可为任意公开账号建镇
- Actions + Pages 部署，每日刷新，可选 GH_PAT 引入真实流量数据

## 适用场景

- 把个人开源作品集做成可漫游的 3D 城市展示
- 在 profile README 中嵌入城市卡片与分享链接
- 按可达性查找当前可参与的开源 issue
- 重放并分享自己的开源仓库成长时间线

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: **Public GitHub repos become a walkable 3D town. Traffic shapes the buildings, residents live there, and Gitber driv
> L67: |Gitber searches in natural language, then drives to the result|repository discovery becomes an interaction rather 
> L103: Forks automatically infer `<owner>.github.io` as the town owner and do **not** call the upstream AI or realtime Wo

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsangjeon/Repolis 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-12-02 47 → 2026-12-31 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `fdacaa33634d` · [字段定义](../../DATASET.md)*
