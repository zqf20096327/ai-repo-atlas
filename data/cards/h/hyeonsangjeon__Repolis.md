# hyeonsangjeon/Repolis

⭐ 47 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/hyeonsangjeon/Repolis) · [官网](https://hyeonsangjeon.github.io/Repolis/) · 个人维护

**把公开 GitHub 仓库变成可漫步 3D 小镇的展示模板**

输入 GitHub 用户名、owner/repo 或仓库 URL，将公开仓库元数据与流量信号（访客、fork、clone、views、stars）投影为可步行的 Three.js 3D 小镇：访客数映射楼高、forks 映射地块宽度、stars 映射屋顶装饰等。仓库按主题分区；Gitber 提供自然语言搜索并驾车带路；支持城市卡片嵌入 README、Growth Replay 时间线、Twin Towns 双人链接。Fork 模板启用 Actions+Pages 即可发布自己的小镇，无需 token；可选配置 GH_PAT 以 enrich 建筑数据。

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

- 公开元数据投影为 3D 城市：流量信号决定建筑形态（访客→楼高、forks→地块、stars→屋顶饰）
- Gitber 自然语言搜索后驾车送达目标仓库
- ?user=<login> 参数即时用任意公开账号重建小镇，无需 token 或登录
- Fork 模板 + GitHub Actions + Pages 即可发布个人小镇，可选 GH_PAT 增强流量数据

## 适用场景

- 在自己的 GitHub profile README 里放一张可交互的城市卡片
- 把某个开源项目以 3D 展馆形式分享给他人
- 用 Walkthrough 找当前适合上手的开源 issue

## 场景标签

 · 领域:开发者工具/数据可视化

## 证据(README 行号)

> L7: **Public GitHub repos become a walkable 3D town. Traffic shapes the buildings, residents live there, and Gitber driv
> L116: Forks automatically infer `<owner>.github.io` as the town owner and do **not** call the upstream AI or realtime Wo
> L131: Repositories are grouped into topic districts with roads, signs, hubs, and a world map. The owner's town refreshes

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsangjeon/Repolis 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-12-03 47 → 2027-01-01 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4ac7a0cfb425` · [字段定义](../../DATASET.md)*
