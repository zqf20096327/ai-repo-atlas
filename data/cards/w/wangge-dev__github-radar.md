# wangge-dev/github-radar

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/wangge-dev/github-radar) · 个人维护 · 中文 README

**本地运行的开源仓库每日监测雷达，供选型者筛项目**

零依赖的本地网页工具：扫描 GitHub 日榜、周榜与关键词组，按 9 维透明打分输出综合推荐、今日新增、潜力新星与本周精选周报。面向想每周挑选开源项目试用/发布的用户。提供 4 套行业赛道模板可增删关键词与关注作者，支持 Windows 计划任务定时扫描、可选 GitHub 个人访问令牌做完整扫描、可选本地文章库对账，并暴露 JSON CLI 命令与 SKILL.md 供 AI 助手读取检索。Python 标准库实现，免安装依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖：Python 标准库本机运行，仅监听 127.0.0.1
- 9 维打分并展示扣分原因，本周精选按综合分取前五
- 4 套行业赛道模板，可自定义关键词与关注作者
- 提供 fresh/top/search/detail 等 JSON CLI 供 AI 助手调用

## 适用场景

- 每周从 GitHub 挑一个开源项目来测试或发布
- 按行业关键词定制赛道持续监测新仓库
- 让 AI 助手基于周选 JSON 检索并给出待测清单

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5: **Python 标准库** · **本机运行** · **免令牌启动** · **支持 AI 助手** · MIT 许可
> L72: > **想按自己的需求深度魔改？**（如新增飞书/企微推送、改打分权重、换行业监测或接入个人 Obsidian 笔记去重）请直接查看 **二次改造与 AI 魔改指南（CUSTOMIZE.md）**，内含文件地图和 5 段开箱即用的
> L126: 让 Claude Code、Codex、Antigravity 或 WorkBuddy 读取 SKILL.md，并指定雷达目录。例如：

## 星数曲线

```mermaid
xychart-beta
    title "wangge-dev/github-radar 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ffeafa2387b8` · [字段定义](../../DATASET.md)*
