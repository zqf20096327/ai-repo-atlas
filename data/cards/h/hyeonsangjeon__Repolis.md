# hyeonsangjeon/Repolis

⭐ 47 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/hyeonsangjeon/Repolis) · [官网](https://hyeonsangjeon.github.io/Repolis/) · 个人维护

**把公开 GitHub 仓库生成为可步行的 3D 城镇可视化网站**

输入 GitHub 登录名、owner/repo 或仓库 URL，Repolis 将公开仓库元数据与累计流量映射为可步行的 3D 城镇：访客数决定建筑高度、fork 决定地块宽度、star 决定屋顶装饰等。基于 Three.js，每日刷新，零构建，MIT 许可；支持 ?user= 与 ?repo= 参数重建任意公开账户的城镇，fork 模板后启用 GitHub Actions + Pages 即可发布自己的城镇，流量数据可通过可选 GH_PAT secret 获取。含 Gitber 自然语言搜索、城市卡片、成长回放等功能。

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

- 将 GitHub 公开元数据与流量信号映射为 3D 建筑参数（高度/宽度/装饰）
- Gitber 支持自然语言搜索并导航到结果仓库
- 城市卡片可复制进 profile README，支持 ?user= / ?repo= 深链
- 模板 + GitHub Actions + Pages 发布自有城镇，无需 PAT

## 适用场景

- 把我的开源仓库作品集展示为一个可交互的 3D 城镇
- 生成城市卡片嵌入 GitHub 个人主页 README
- 通过 Open Source Quests 找到适合上手的贡献 issue

## 场景标签

 · 领域:开发者工具/数据可视化

## 证据(README 行号)

> L7: **Public GitHub repos become a walkable 3D town. Traffic shapes the buildings, residents live there, and Gitber driv
> L101: - **The city points outward to real work.** **Open Source Quests** makes one anonymous public GitHub search only w

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsangjeon/Repolis 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-11-25 47 → 2026-12-24 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c39749c91fe5` · [字段定义](../../DATASET.md)*
