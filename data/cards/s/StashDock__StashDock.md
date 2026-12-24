# StashDock/StashDock

⭐ 1,205 · HTML · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/StashDock/StashDock) · [官网](https://stashdock.app) · 组织维护 · 中文 README

**本地可视化上下文库：管理链接/文件/提示词供 AI 对话复用**

StashDock 将散落在书签、文件夹和历史会话中的参考资料集中到本地个人库，以卡片形式浏览检索，再插入到 AI 对话中。提供三 种形态：桌面应用（Windows/macOS）、ChatGPT 侧边栏插件、DeepSeek Harness 插件，另有 Chrome 扩展捕获网页；通过 MCP 协议与 Skills 暴露引用检索、保存和标签整理工具。数据存于本地设备，不自动跨机同步。AGPL v3 许可，技术栈为 Tauri/Rust 与 SQLite FTS5。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面端、ChatGPT 插件、DeepSeek Harness 插件共享同一本地库
- 通过 MCP 协议与 Skill 暴露引用检索、上下文捕获与标签整理工具
- 从 Chrome/Edge/Firefox/Safari 导入书签，Chrome 扩展可捕获页面链接与可读内容
- 本地存储，SQLite FTS5 全文检索，用户自行选择提供给 AI 的内容

## 适用场景

- 为 AI 会话准备可复用的项目参考资料与提示词/规则
- 浏览网页时一键保存页面到个人上下文库
- 按标签组织上下文集合，跨任务与跨 AI 应用复用

## 场景标签

`知识库管理` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L31: StashDock brings that context into one personal library on your computer.
> L70: |Reference import|Import bookmarks from Chrome, Edge, Firefox and Safari; add links, local files and notes for prom
> L78: StashDock exposes library tools through the Model Context Protocol (MCP) and

## 星数曲线

```mermaid
xychart-beta
    title "StashDock/StashDock 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 651 --> 1259
    line [701, 754, 781, 804, 806, 821, 851, 883, 912, 940, 963, 996, 1015, 1030, 1053, 1077, 1099, 1086, 1113, 1169, 1200, 1199, 1201, 1202, 1209, 1209]
```

2026-11-25 701 → 2026-12-24 1,209（+508）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ffdfaac12309` · [字段定义](../../DATASET.md)*
