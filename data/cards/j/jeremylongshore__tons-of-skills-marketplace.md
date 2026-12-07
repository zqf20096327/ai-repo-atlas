# jeremylongshore/tons-of-skills-marketplace

⭐ 2,976 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/jeremylongshore/tons-of-skills-marketplace) · [官网](https://tonsofskills.com) · 组织维护

**模型无关的 agent 技能市场，含 ccpi 包管理器**

由 Intent Solutions 运营的 agent 技能平台：以 harness-free 的规范技能层为源，通过经验证的适配器投影到 Claude Code 等运行环境；收录 428 个目录插件、2,716 个技能、19 个分类。提供 ccpi CLI（pnpm/npm 分发）与 Claude Code 内一条命令安装整个市场。外部插件默认镜像托管，源仓库保持权威，内容锁定文件固定上游作者、许可与 commit。仓库脚手架为 MIT 许可，各插件保留自身许可。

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

- harness-free 规范技能层，Claude Code 为当前经原生验证的运行环境
- ccpi CLI 与 Claude Code 内 /plugin marketplace add 一条命令安装
- 428 插件 / 2,716 技能 / 19 分类，每个数字附可复现命令
- 镜像默认托管：上游源锁定、贡献回传上游而非改镜像

## 适用场景

- 为 Claude Code agent 批量安装 DevOps、安全等类别的技能包
- 按类别或按任务浏览与检索 agent 技能目录
- 将自己的技能插件提交到市场并获得来源归档

## 场景标签

 · 领域:LLM 生态/agent 技能市场

## 证据(README 行号)

> L7: **A model-agnostic agent-skills platform.** The canonical layer is harness-free by construction; Claude Code is curr
> L54: |428|catalog plugins (catalog-entry cohort)|`node scripts/generate-readme-toc.mjs` over `marketplace.extended.json`
> L100: The 19 categories below link into the live marketplace. Plugin counts are the catalog-entry cohort — regenerated f

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/tons-of-skills-marketplace 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2858 --> 2986
    line [2868, 2909, 2911, 2915, 2916, 2918, 2922, 2924, 2925, 2926, 2932, 2935, 2941, 2945, 2948, 2952, 2953, 2957, 2959, 2964, 2965, 2971, 2974, 2976]
```

2026-11-07 2,868 → 2026-12-07 2,976（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1efd4aab13c2` · [字段定义](../../DATASET.md)*
