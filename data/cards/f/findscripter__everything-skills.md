# findscripter/everything-skills

⭐ 15 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/findscripter/everything-skills) · [官网](https://findscripter.github.io/everything-skills/) · 个人维护 · 中文 README

**为 agent 检索/组合/安装技能的目录与工具库**

以目录形式组织 1115 个 agent 技能（1094 在册、21 归档、1 模板），覆盖 11 个分卷，配 6797 条关系边；另索引 7734 个外部技能仓库条目。用户按任务检索技能、通过 search/bundle/compose 获取元数据与组合方案，经由 Claude Code 插件市场、skills CLI 或 Node.js CLI（无第三方依赖）安装到自己的 agent 环境。README 强调条目的评审状态与许可需另行核验，未捆绑外部仓库的技能正文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1115 个技能分 11 卷，共 6797 条关系边、7734 条外部仓库索引
- CLI 无第三方依赖，支持 search/bundle/compose/show 命令
- 可通过 Claude Code 插件市场按卷安装或经 skills CLI 安装单个技能
- 含可复现示例（如 Nix 技能包构建与分布修复案例）

## 适用场景

- 接手陌生代码库时按任务检索并组合 onboarding 类技能
- 让 Claude Code/Codex agent 按需加载评审、调试类技能
- 查找并索引 GitHub 上的技能仓库与市场资源

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L9:  Skill catalog · Knowledge graph · Skill repositories · Contributing
> L13:  1115 skills · 11 volumes · 6797 relation edges · 7734 indexed entries
> L19: Use the library directly from GitHub: search by task, retrieve only the skills you select, and get composition plan

## 星数曲线

```mermaid
xychart-beta
    title "findscripter/everything-skills 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-22", "2026-12-31"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-12-02 12 → 2026-12-31 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `fdda6cddb38d` · [字段定义](../../DATASET.md)*
