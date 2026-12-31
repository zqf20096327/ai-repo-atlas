# unintended0x/zane-wechat-sync

⭐ 4 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/unintended0x/zane-wechat-sync) · 个人维护 · 中文 README

**把微信公众号文章抓取归档到本地的 Agent Skill**

一个符合 Agent Skills 规范的技能（SKILL.md + 脚本），把公众号文章的标题清单、正文 Markdown 与配图抓取到本地，支持增量续跑、自动去重、图片本地化与限流退避。仅用 Python 标准库，无需登录、第三方服务、Docker 或 pip 安装，Python 3.9+ 可运行；脚本也可单独作为命令行工具使用。面向使用 Claude Code 等兼容 agent 或 Obsidian/本地归档的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 增量续跑与累计合并：重复运行只补新增
- 配图本地化，断网可读，文件名按 URL 哈希去重
- 零依赖：只用 Python 标准库，无 pip install
- 兼容 Agent Skills 规范，脚本可单独作 CLI 使用

## 适用场景

- 把常读公众号的文章归档到 Obsidian 阅读
- 给 AI agent 提供公众号文章做摘要与跨篇对比
- 分批维护多个公众号的本地文章清单

## 场景标签

`网页抓取` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L3: 把微信公众号的文章抓取归档到本地——标题清单、正文 Markdown、配图一次存下来，方便用 Obsidian 阅读，或交给 AI agent 做摘要和跨篇对比。
> L18: 这是一个符合 Agent Skills 规范的 skill（`SKILL.md` + `scripts/`），兼容 Claude Code、WorkBuddy、Codex 等支持该规范的 agent。

## 星数曲线

```mermaid
xychart-beta
    title "unintended0x/zane-wechat-sync 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `3aef995468f9` · [字段定义](../../DATASET.md)*
