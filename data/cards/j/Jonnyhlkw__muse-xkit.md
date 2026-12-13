# Jonnyhlkw/muse-xkit

⭐ 290 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Jonnyhlkw/muse-xkit) · 个人维护 · 中文 README

**给 AI Agent 免登录读取 X 的 CLI 技能包**

一个纯 Python 标准库实现的 CLI 工具包，让 AI Agent 不用 X API 密钥和账号 cookie 即可只读访问 X：读帖、读评论、扒时间线、搜索（支持中英日韩西）、看趋势热榜、跟踪关键词涨速。每条能力挂在多通道回退链上（FxEmbed、Nitter 公开实例、本地 SearXNG、Exa、RSSHub、浏览器兜底），通道失效自动落下一腿，status 命令探活全部通道。自带 SKILL.md，可装入 Muse 等支持技能目录的 Agent 框架；也可直接跑脚本。仅支持只读操作，不登录、不发帖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无 X API 密钥、无 cookie，Python 3 标准库零依赖（另需 curl）
- 八条命令覆盖读帖/评论/时间线/搜索/趋势/热榜/涨速跟踪/通道探活
- 每条能力带多通道回退链，搜索为七腿并行合并去重
- 自带 SKILL.md，可被 Muse 等 Agent 框架按技能目录识别调用

## 适用场景

- 让 AI Agent 免费读取 X 帖子、评论与账号时间线
- 多语言关键词搜索 X 并跟踪话题涨速
- 查看 X 趋势榜与中文平台热搜榜

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L8: 让你的 AI Agent 免费读 X：不用 X API 密钥、不用账号 cookie。读帖全文、看评论、扒账号时间线、关键词搜索，一条命令一个入口；每条能力背后是多通道回退链（FxEmbed、Nitter 公开实例、本地 SearX
> L37: muse-xkit 是给 Muse 用的技能包（Muse 实测可用），其他支持技能目录的 Agent 框架同样可按 SKILL.md 使用。脚本文件名为 `scripts/xkit.py`，命令名仍是 xkit。
> L126: 本仓自带 `SKILL.md`（含 name + description frontmatter），克隆到 Muse 的 `~/workspace/custom-skills/muse-xkit` 即可被识别为技能（Muse 实

## 星数曲线

```mermaid
xychart-beta
    title "Jonnyhlkw/muse-xkit 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-13"]
    y-axis "stars" 78 --> 309
    line [97, 290]
```

2026-12-12 97 → 2026-12-13 290（+193）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `8d0d6cb22611` · [字段定义](../../DATASET.md)*
