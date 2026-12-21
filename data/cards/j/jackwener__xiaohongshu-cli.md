# jackwener/xiaohongshu-cli

⭐ 2,804 · Python · 推送 2026-12-19 · [GitHub](https://github.com/jackwener/xiaohongshu-cli) · 个人维护 · 中文 README

**面向人类与 AI Agent 的小红书终端 CLI：搜索、阅读、互动与发布**

基于逆向工程 API 的小红书命令行工具，覆盖认证（浏览器 Cookie 提取/二维码登录）、关键词/用户/话题搜索、笔记与评论阅读、推荐 Feed、点赞收藏关注、图文笔记发布及通知查看。输出支持 YAML/JSON 结构化格式，非 TTY 环境默认 YAML。内置反风控机制：macOS Chrome 指纹一致性、高斯抖动延迟、验证码冷却与指数退避。附带 SKILL.md，可通过 Skills CLI 安装为 AI Agent 技能。通过 uv/pipx 安装，Cookie 默认 7 天有效期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 搜索/阅读/互动/发布全流程命令，支持 YAML/JSON 结构化输出
- 多浏览器 Cookie 自动提取与二维码扫码登录
- 内置反风控机制：指纹一致性、高斯抖动、验证码退避
- 自带 SKILL.md，可安装为 AI Agent 技能

## 适用场景

- 在终端搜索和阅读小红书笔记与评论
- 让 AI Agent 按结构化输出调用小红书数据
- 批量管理点赞、收藏、关注等互动操作
- 通过命令行发布图文笔记

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: A terminal-first Xiaohongshu (小红书 / RedNote) CLI for humans and AI agents — search, read, comment, interact, and pub
> L139: ## Use as AI Agent Skill
> L141: xiaohongshu-cli ships with a `SKILL.md` that teaches AI agents how to use it.

## 星数曲线

```mermaid
xychart-beta
    title "jackwener/xiaohongshu-cli 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2766 --> 2807
    line [2769, 2770, 2772, 2776, 2779, 2786, 2789, 2798, 2801, 2804]
```

2026-12-10 2,769 → 2026-12-21 2,804（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `234b22b22285` · [字段定义](../../DATASET.md)*
