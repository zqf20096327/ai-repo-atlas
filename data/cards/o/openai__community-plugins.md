# openai/community-plugins

⭐ 69 · JavaScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/openai/community-plugins) · 组织维护

**面向开发者与企业的 Codex 插件 Git 市场目录**

由 Git 仓库承载的 Codex 插件市场，收录若干公开插件，每个插件附带清单、安装指南、测试与许可声明。用户在 Codex 中通过「Add plugin marketplace」以仓库 slug 或 clone URL 添加市场（支持 sparse paths 按需拉取），或用 codex plugin marketplace add 命令加载目录后按需安装单个插件；添加市场仅使其目录可浏览，不会自动安装或认证插件。收录插件覆盖 Grafana 可观测性、评审审计、React Native 迁移、CAD/CAM 等用途，多数插件要求 Node.js 22.19 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Git-backed 插件市场，支持 sparse paths 按需加载目录
- 每个插件附带 manifest、setup guide、测试与许可声明
- 提供 CLI（codex plugin marketplace add/upgrade）与 GUI 两种接入方式
- 收录 Grafana Observability、ReviewOps、CAD/CAM 互操作等 8 个插件

## 适用场景

- 在 Codex 中浏览并按需安装开源社区插件
- 企业 fork 或私有镜像方式分发内部插件市场
- 安装前审查插件 manifest、权限与许可

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: A public, Git-backed marketplace of Codex plugins that developers, prospects,
> L7: The CDE team stewards this collection of public plugins for enterprise use
> L100: ## Available plugins

## 星数曲线

```mermaid
xychart-beta
    title "openai/community-plugins 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 18 --> 73
    line [22, 23, 24, 25, 26, 27, 28, 29, 31, 36, 38, 50, 67, 69]
```

2026-11-20 22 → 2026-12-19 69（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `97d249668aff` · [字段定义](../../DATASET.md)*
