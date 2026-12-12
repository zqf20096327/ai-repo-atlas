# Jonnyhlkw/muse-xkit

⭐ 290 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Jonnyhlkw/muse-xkit) · 个人维护 · 中文 README

**给 AI Agent 免登录免费读取与搜索 X 的 Python 技能包**

单文件 CLI 技能包（scripts/xkit.py，Python 3.8+ 标准库、零第三方依赖），为 AI Agent 提供对 X（Twitter）的只读访问：读帖、读评论、扒时间线、多语言搜索、趋势榜、中文平台热榜与关键词涨速跟踪。每条能力挂在免费公开通道回退链上（FxEmbed、Nitter 公开实例、本地 SearXNG、Exa、RSSHub 等），通道失败自动落下一条，status 命令探测全部通道。附带 SKILL.md 可被 Muse 等 Agent 框架识别；明确不使用账号 cookie、不绕登录墙。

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

- 八条子命令覆盖读帖/评论/时间线/搜索/趋势/热榜/涨速跟踪
- 多通道回退链：通道失效自动切换，status 一键探测健康状态
- 零第三方依赖：Python 3 标准库实现，不需要 pip 安装
- 自带 SKILL.md，克隆即被支持技能目录的 Agent 框架识别

## 适用场景

- 让 AI Agent 读取指定 X 帖子全文与评论作为输入
- 用自然语言在 X 上做多语言关键词搜索与话题摸底
- 跟踪关键词在 X 上的发帖量与互动量变化趋势
- 抓取微博/知乎/B站等中文平台热榜做舆情参考

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L8: 让你的 AI Agent 免费读 X：不用 X API 密钥、不用账号 cookie。读帖全文、看评论、扒账号时间线、关键词搜索，一条命令一个入口；每条能力背后是多通道回退链（FxEmbed、Nitter 公开实例、本地 SearX
> L37: muse-xkit 是给 Muse 用的技能包（Muse 实测可用），其他支持技能目录的 Agent 框架同样可按 SKILL.md 使用。脚本文件名为 `scripts/xkit.py`，命令名仍是 xkit。
> L125: 本仓自带 `SKILL.md`（含 name + description frontmatter），克隆到 Muse 的 `~/workspace/custom-skills/muse-xkit` 即可被识别为技能（Muse 实


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `f1be66e9b676` · [字段定义](../../DATASET.md)*
