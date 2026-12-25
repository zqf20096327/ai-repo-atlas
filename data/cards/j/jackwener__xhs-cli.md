# jackwener/xhs-cli

⭐ 728 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/jackwener/xhs-cli) · 个人维护 · 中文 README

**小红书命令行工具：终端内搜索、阅读、互动笔记**

基于逆向 API 与 camoufox 反指纹浏览器的命令行工具，支持关键词搜索、阅读笔记与评论、查看用户资料与粉丝、获取推荐 Feed、话题搜索，以及点赞/收藏/评论/删除/发布图文等互动操作。认证从 Chrome 提取 cookie 或终端二维码扫码登录，xsec_token 自动缓存，所有数据命令支持 --json 输出。另附带 SKILL.md，可被支持 .agents/skills/ 的 AI Agent 自动发现并调用。首次运行需下载 camoufox 浏览器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 搜索、阅读、用户资料、Feed、话题查询及点赞/收藏/评论/发布全命令覆盖
- camoufox 反指纹 Firefox 浏览，从 window.__INITIAL_STATE__ 提取数据
- Cookie 自动提取、扫码登录与 xsec_token 自动缓存
- 自带 SKILL.md，可被 AI Agent 自动学习调用

## 适用场景

- 在终端里搜索和阅读小红书笔记与评论
- 用命令行批量管理点赞、收藏与评论互动
- 让 AI Agent 通过 skills 机制自动调用小红书操作

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L11: 小红书命令行工具 — 在终端中搜索笔记、查看主页、点赞、收藏、评论。
> L182: xhs-cli 自带 `SKILL.md`，让 AI Agent 能自动学习并使用本工具。
> L203: 添加后，支持 `.agents/skills/` 的 AI Agent 会自动发现并使用 xhs-cli 命令。

## 星数曲线

```mermaid
xychart-beta
    title "jackwener/xhs-cli 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 712 --> 729
    line [713, 714, 715, 716, 720, 722, 723, 724, 725, 727, 728]
```

2026-12-10 713 → 2026-12-25 728（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f229f1a15de6` · [字段定义](../../DATASET.md)*
