# jeremylongshore/tons-of-skills-marketplace

⭐ 3,009 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jeremylongshore/tons-of-skills-marketplace) · [官网](https://tonsofskills.com) · 组织维护

**面向 Claude Code 等运行环境的 agent 技能市场与 ccpi 包管理器**

一个模型无关的 agent-skills 平台，仓库内含 432 个目录插件、2,710 个去重技能，按 19 个类别组织。核心机制：无运行环境绑定的规范层（canonical layer）+ 已验证的适配器投影 + 四类工件区分（canonical skill/generated adapter/first-party package/upstream mirror）；外部插件默认以镜像方式托管，来源作者、许可证与固定 commit 记录在内容锁文件中。分发途径包括 Claude Code 内的 /plugin marketplace 命令、npm 上的 ccpi CLI 与 378 个已发布 npm 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ccpi CLI（pnpm/npm 分发）可安装 devops-automation-pack 等技能包
- 四类工件区分表：canonical/generated/first-party/upstream mirror 按来源可辨识
- 镜像托管模式：上游来源锁定于内容锁文件并记录作者与许可证
- 认证体系（T0–T4）规划中，当前明确声明'尚未认证'

## 适用场景

- 在 Claude Code 中一键添加并浏览整个插件市场
- 用 ccpi CLI 安装 DevOps 自动化等预打包技能集
- 为外部 agent 运行环境查找与分发技能，同时保留上游出处

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: **A model-agnostic agent-skills platform.** The canonical layer is harness-free by construction; Claude Code is curr
> L55: |2,710|marketplace-visible skills (distinct)|`node -e "import('./scripts/corpus-resolver.mjs').then(m=>console.log(
> L100: The 19 categories below link into the live marketplace. Plugin counts are the catalog-entry cohort — regenerated f

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/tons-of-skills-marketplace 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2942 --> 3015
    line [2948, 2952, 2953, 2957, 2959, 2964, 2965, 2971, 2974, 2976, 2980, 2989, 2990, 2989, 2991, 2992, 2994, 2996, 3001, 3002, 3003, 3005, 3009]
```

2026-11-26 2,948 → 2026-12-25 3,009（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b2f2f5a82a6e` · [字段定义](../../DATASET.md)*
