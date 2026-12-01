# lcy362/flint

⭐ 45 · TypeScript · MIT · 推送 2026-11-14 · [GitHub](https://github.com/lcy362/flint) · [官网](https://flint.lichuanyang.top) · 个人维护 · 中文 README

**本地优先的个人 AI skills 资产管理器：集中管理并部署到各 agent**

Flint 将分散在各 agent 与项目中的 skills 集中到本地磁盘的普通目录，提供浏览、搜索、打标签、去重与一键部署（symlink/copy）功能；skills 本体为开放格式的 SKILL.md 目录，无云端、无账号、无遥测。界面含 Library、Agents、Presets、Projects、Health 六类模块，Health 提供六维检查与一键修复。通过 npm 分发，要求 Node.js ≥ 20，启动本地 Web 服务（默认端口 8787）。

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

- skills 仅以本地 SKILL.md 目录存在，可随时用 git 编辑与提交
- 向 agent 与项目目录一键部署，支持 symlink/copy 两种模式
- 去重、破损引用与配置问题在 Health 页集中检查并修复
- Presets 技能包一次部署到指定目录

## 适用场景

- 统一管理写在不同 agent 里的个人 skills 库
- 按标签策略把技能同步到项目 .agents/skills 目录
- 切换 agent 工具时零迁移成本地携带全部技能资产

## 场景标签

 · 领域:AI 开发工具/skills 资产管理

## 证据(README 行号)

> L21: Flint is a local-first personal AI skills asset manager — it centralizes the skills used by all of your agents, wit
> L116: |**Agents**|One card per actual skill directory (agents sharing a directory merge into one card and share one stra
> L104: - **Top-level `tags` in the skill file (recommended)**: written into the frontmatter of each `SKILL.md`, natively 

## 星数曲线

```mermaid
xychart-beta
    title "lcy362/flint 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-28", "2026-12-01"]
    y-axis "stars" 32 --> 46
    line [35, 37, 38, 33, 40, 41, 42, 43, 44, 45, 45]
```

2026-10-29 35 → 2026-12-01 45（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `4d7897a47fa7` · [字段定义](../../DATASET.md)*
