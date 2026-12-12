# XiaoZheBrother/dsh-bilibili-dafeiyu

⭐ 4 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/XiaoZheBrother/dsh-bilibili-dafeiyu) · 个人维护 · 中文 README

**让 AI 角色/Agent 运营 B 站账号的 DSH 插件工作台**

DeepSeek Harness（DSH）的 Bilibili 账号运营插件：绑定 B 站账号后，Agent 可搜索视频、读字幕与评论、回复评论、按时间点发弹幕（每日限额 1–3 条）、撰写口播稿并投稿成片。提供本地 Web 工作台，含首页/互动/创作/成长/直播间五个入口与六个设置页；支持峰谷时段调度、发送回执留存、记忆画像与来源溯源，公开互动默认关闭需手动启用。需 DSH 0.2.1-rc.5、Node.js 22.19+ 与 Python 3.10+（投稿需 3.11+），仅在 Windows 的 web profile 验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 评论守护、自动弹幕与投稿均带额度、频率与默认关闭等约束
- 互动记录与创作草稿保留原话、版本和发送回执，可溯源定位
- v0.3.2+ 提供统一上下文预算内的记忆选择、召回与只读记忆画像
- 峰谷调度仅限谷时启动自动任务，统一按北京时间计算

## 适用场景

- 给 AI 角色绑定 B 站账号，自主浏览视频并记录经历
- 让角色守护自己视频下的评论并按限额回复
- 把角色写好的口播稿整理成片并投稿到 B 站
- 审阅角色的互动原话、草稿版本与成长记忆

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: A DeepSeek Harness (DSH) plugin for Bilibili account workflows: video discovery, comment replies, danmaku, publishin
> L33: 这是一个 DeepSeek Harness（DSH）插件，适用于你自己的 AI 角色，不绑定“大肥鱼”的名字或人设。给角色绑定一个 B 站账号，她就可以围绕感兴趣的话题逛视频、回评论、发弹幕，把遇到的人和事记下来，还能把一段经历写
> L89: 已在 Windows 的 DSH `web` profile 验证。以下命令使用 PowerShell，环境为 DeepSeek Harness 0.2.1-rc.5、Node.js 22.19+。基础工作台需要 Python 3

## 星数曲线

```mermaid
xychart-beta
    title "XiaoZheBrother/dsh-bilibili-dafeiyu 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-29 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `393cd86ac8b0` · [字段定义](../../DATASET.md)*
