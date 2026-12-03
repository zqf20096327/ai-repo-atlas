# StashDock/StashDock

⭐ 851 · HTML · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/StashDock/StashDock) · [官网](https://stashdock.app) · 个人维护 · 中文 README

**面向 AI 对话的本地个人上下文库：收集并复用参考资料**

StashDock 将网页链接、本地文件与提示词/规则集中存为本机上的可视化个人库，用卡片、搜索、收藏与标签组织，通过复制或拖拽把选中的资料带入任意 AI 对话。提供 Windows/macOS 桌面应用、ChatGPT 插件（侧边栏插入选中引用）、DeepSeek Harness 插件，并通过 MCP 与 Skill 暴露检索、保存与标签整理工具。数据存储在本地设备（SQLite FTS5），不同电脑不自动同步。许可为 AGPL v3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 浏览器书签一键导入（Chrome/Edge/Firefox/Safari，无需扩展）
- Chrome 扩展捕获当前页面链接、可读内容与封面
- 通过 MCP 与 Skill 支持参考资料检索推荐、对话内容入库、标签整理
- 本地存储与 SQLite FTS5 全文检索，不同设备不自动同步

## 适用场景

- 把分散在书签、文件夹和历史对话里的资料集中管理，随时带入 AI 对话
- 为项目或设计调研维护可复用的参考资料库
- 让 MCP 客户端按当前任务检索并复用已保存的笔记与链接

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L31: StashDock brings that context into one personal library on your computer.
> L78: StashDock exposes library tools through the Model Context Protocol (MCP) and

## 星数曲线

```mermaid
xychart-beta
    title "StashDock/StashDock 星数(近 25 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03"]
    y-axis "stars" 0 --> 931
    line [51, 59, 60, 68, 171, 195, 220, 252, 295, 332, 378, 455, 514, 560, 572, 584, 643, 678, 701, 754, 781, 804, 806, 821, 851]
```

2026-10-30 51 → 2026-12-03 851（+800）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `96c83e76e7ac` · [字段定义](../../DATASET.md)*
