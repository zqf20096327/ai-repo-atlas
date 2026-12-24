# jeremylongshore/tons-of-skills-marketplace

⭐ 3,005 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jeremylongshore/tons-of-skills-marketplace) · [官网](https://tonsofskills.com) · 组织维护

**面向 Claude Code 等代理的技能插件市场与包管理器**

由 intentsolutions.io LLC 运营的模型无关 agent 技能市场：收录 430 个目录插件、2,693 个去重技能，按 19 个类别组织。核心机制是 harness-free 的规范层加已验证的适配器（Claude Code 为当前已验证的运行环境），区分规范技能、生成适配器、一方包与上游镜像四类产物；外部插件默认镜像托管并记录上游作者、许可证与提交。通过 Claude Code 内命令或 ccpi CLI 安装，浏览界面在 tonsofskills.com。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 430 个目录插件、2,693 个去重技能、19 个类别的可复现计数
- harness-free 规范层 + 已验证适配器（Claude Code 为已验证环境）
- ccpi CLI 与 Claude Code marketplace 命令两种安装路径
- 镜像托管记录上游作者/许可证/提交，认证分层计划尚未上线

## 适用场景

- 为 Claude Code 查找和安装 DevOps、安全、AI 等类别的技能插件
- 通过 ccpi 一键安装预打包的技能组合（cowork bundles）
- 以镜像源方式托管外部技能插件并保留上游出处

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **A model-agnostic agent-skills platform.** The canonical layer is harness-free by construction; Claude Code is curr
> L54: |430|catalog plugins (catalog-entry cohort)|`node scripts/generate-readme-toc.mjs` over `marketplace.extended.json`
> L100: The 19 categories below link into the live marketplace. Plugin counts are the catalog-entry cohort — regenerated f

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/tons-of-skills-marketplace 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 2939 --> 3011
    line [2945, 2948, 2952, 2953, 2957, 2959, 2964, 2965, 2971, 2974, 2976, 2980, 2989, 2990, 2989, 2991, 2992, 2994, 2996, 3001, 3002, 3003, 3005]
```

2026-11-25 2,945 → 2026-12-24 3,005（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4c63d02e42ce` · [字段定义](../../DATASET.md)*
