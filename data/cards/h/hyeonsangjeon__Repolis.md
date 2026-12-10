# hyeonsangjeon/Repolis

⭐ 47 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/hyeonsangjeon/Repolis) · [官网](https://hyeonsangjeon.github.io/Repolis/) · 个人维护

**把 GitHub 公共仓库变成可漫步 3D 小镇的可视化模板**

Repolis 将 GitHub 公共元数据投影为可漫游的 3D 城镇：访问量决定楼高、fork 决定地块宽度、clone 决定装饰，仓库按主题分区；内置自然语言搜索助手 Gitber、出租车导航、城市卡片生成、成长回放、开源任务推荐等功能。用户输入 GitHub 用户名即可秒级生成城镇，也可 fork 模板通过 GitHub Actions + Pages 部署自己的版本；可选配置 GH_PAT 以获取流量数据。仅使用公开元数据，无需注册或 token。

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

- 公共 GitHub 元数据→建筑形态的映射（访客数=楼高、fork=地块、stars=屋顶装饰）
- Gitber 自然语言搜索并驾车导航到目标仓库
- ?user=<login> 任意账号即时生成城镇，无需 token
- Fork 模板 + GitHub Actions/Pages 即可发布自己的城镇

## 适用场景

- 把我的开源作品集做成可漫游的 3D 展览
- 在个人主页 README 中嵌入城市卡片分享仓库
- 为访客推荐可入手的开源贡献任务

## 场景标签

 · 领域:开发者工具/数据可视化

## 证据(README 行号)

> L7: **Public GitHub repos become a walkable 3D town. Traffic shapes the buildings, residents live there, and Gitber driv
> L33: |Gitber searches in natural language, then drives to the result|repository discovery becomes an interaction rather 
> L66: |publish my own Repolis|use the template, enable Actions + Pages, run **Refresh Repolis data** once|your fork owner

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsangjeon/Repolis 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-11-11 47 → 2026-12-10 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `70ed30526aef` · [字段定义](../../DATASET.md)*
