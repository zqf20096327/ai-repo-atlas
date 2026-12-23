# jeremylongshore/tons-of-skills-marketplace

⭐ 3,003 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jeremylongshore/tons-of-skills-marketplace) · [官网](https://tonsofskills.com) · 组织维护

**面向 agent 开发者的模型无关技能市场与 ccpi 包管理器**

模型无关的 agent 技能市场，包含 430 个目录插件、2,693 个可见技能、355 个 agent 定义，按 19 类组织。规范层与 harness 解耦，Claude Code 为当前已验证的接入路径，其他 harness 待验证后标记。区分四类工件（规范技能/生成适配器/一方包/上游镜像），外部插件镜像化托管并记录来源、许可与固定 commit；提供 ccpi CLI 与 cowork 一键下载包，开发需 Node.js ≥22.12.0 与 pnpm。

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

- 2,693 个市场可见技能、430 个目录插件，每项数字附可复现命令
- harness-free 规范层 + 已验证适配器机制，Claude Code 为已验证原生路径
- 四类工件区分与镜像默认的外部插件溯源（.source.json、内容锁文件）
- ccpi CLI 支持按包安装，如 devops-automation-pack

## 适用场景

- 为 Claude Code 一键安装整个技能市场
- 按类别或任务场景查找并下载 agent 技能插件
- 为外部插件贡献镜像并向上游回流改进

## 场景标签

 · 领域:AI 基础设施/agent 技能生态

## 证据(README 行号)

> L7: **A model-agnostic agent-skills platform.** The canonical layer is harness-free by construction; Claude Code is curr
> L54: |430|catalog plugins (catalog-entry cohort)|`node scripts/generate-readme-toc.mjs` over `marketplace.extended.json`
> L161: ## License

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/tons-of-skills-marketplace 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 2935 --> 3009
    line [2941, 2945, 2948, 2952, 2953, 2957, 2959, 2964, 2965, 2971, 2974, 2976, 2980, 2989, 2990, 2989, 2991, 2992, 2994, 2996, 3001, 3002, 3003, 3003]
```

2026-11-24 2,941 → 2026-12-23 3,003（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8c01164bf126` · [字段定义](../../DATASET.md)*
