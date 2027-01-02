# jackwener/xiaohongshu-cli

⭐ 2,852 · Python · 推送 2026-12-30 · [GitHub](https://github.com/jackwener/xiaohongshu-cli) · 个人维护 · 中文 README

**给用户与 AI Agent 用的小红书终端 CLI：搜索、阅读、互动、发布**

基于逆向 Web API 的小红书命令行工具，功能覆盖浏览器 Cookie 提取与扫码登录、关键词/用户/话题搜索、笔记与评论阅读、推荐 Feed、点赞收藏评论回复、图文笔记发布与通知查询。面向人类用户与 AI Agent 双类使用者：支持 --yaml/--json 结构化输出，非 TTY 默认 YAML；内置 macOS Chrome 指纹一致性、高斯抖动延迟、验证码冷却与指数退避等反风控机制；自带 SKILL.md 供 Agent 技能安装。Cookie 默认 7 天有效，请求内置约 1-1.5 秒延迟。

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

- 搜索、阅读、社交互动、图文发布、通知查询的一站式命令集
- 自动检测并提取十余种浏览器的 Cookie，支持二维码登录
- --yaml/--json 结构化输出，非 TTY 环境默认 YAML，适合 Agent 调用
- 指纹一致性、高斯抖动、验证码冷却等反风控机制

## 适用场景

- 让 Claude Code 等 AI Agent 通过 SKILL.md 代为操作小红书
- 终端中批量搜索与阅读笔记、导出结构化数据
- 创作者在命令行管理笔记发布与互动

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: A terminal-first Xiaohongshu (小红书 / RedNote) CLI for humans and AI agents — search, read, comment, interact, and pub
> L145: xiaohongshu-cli ships with a `SKILL.md` that teaches AI agents how to use it.

## 星数曲线

```mermaid
xychart-beta
    title "jackwener/xiaohongshu-cli 星数(近 20 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2761 --> 2859
    line [2769, 2770, 2772, 2776, 2779, 2786, 2789, 2798, 2801, 2804, 2805, 2808, 2814, 2820, 2821, 2823, 2829, 2846, 2851, 2851]
```

2026-12-10 2,769 → 2027-01-02 2,851（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2a4023624240` · [字段定义](../../DATASET.md)*
