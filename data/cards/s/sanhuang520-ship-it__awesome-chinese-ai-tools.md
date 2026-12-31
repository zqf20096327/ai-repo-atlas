# sanhuang520-ship-it/awesome-chinese-ai-tools

⭐ 14 · HTML · MIT · 推送 2026-12-28 · [GitHub](https://github.com/sanhuang520-ship-it/awesome-chinese-ai-tools) · [官网](https://sanhuang520-ship-it.github.io/awesome-chinese-ai-tools/) · 个人维护 · 中文 README

**中文 Agent Skills 目录：212 条可安装条目，13 个原创带实测证据**

一个面向支持 Skills 机制客户端（Codex/Claude Code/Cursor）的中文 Agent Skills 合集：13 个自研中文 Skill（排版、拆书、教案、电商文案校样等）加 212 个来自 164 个来源仓库的条目。项目通过 Vercel Labs 的 skills CLI 安装，用 GitHub Actions 定期复检来源仓库并重建清单；对每个原创 Skill 记录发现、安装、自动触发与任务完成四层测试证据，失败记录公开保留。当前仅完成 Codex 端任务级实测，Claude Code 部分覆盖，Cursor 未测。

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

- 13 个自研中文 Skill，Codex 端 13/13 自动触发实测，失败记录公开
- 212 个条目来自 164 个来源仓库，定期自动复检并公开运行日志
- 提供兼容性四层测试法、不触发诊断树与只读安装前审计器
- npx skills add 单项/批量安装，附 30 秒上手示例任务

## 适用场景

- 为 Codex/Claude Code 找中文场景的现成 Skill
- 参考其四层测试法验证 Skill 是否真的自动触发
- 想写自己的 SKILL.md 时借鉴其边界声明写法
- 排查 Skill 装了但不触发的问题

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: # 中文 AI Skills 库
> L7:  中文 Agent Skills 合集：可搜索、可安装、带实测证据 · Chinese Agent Skills / Chinese AI Skills directory with reproducible Codex evide
> L52: > ③ 212 个 Skill 条目来自 164 个仓库，来源仓库**定期复检**一次还在不在（最近 2026-12-21），不转述无法复核的 AI 新闻
> L99: **Skills 是给 AI 助手加的「专业技能包」。**

## 星数曲线

```mermaid
xychart-beta
    title "sanhuang520-ship-it/awesome-chinese-ai-tools 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-15", "2026-12-31"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-01 11 → 2026-12-31 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `3bc8d7991a50` · [字段定义](../../DATASET.md)*
