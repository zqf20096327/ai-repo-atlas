# StashDock/StashDock

⭐ 1,210 · HTML · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/StashDock/StashDock) · [官网](https://stashdock.app) · 组织维护 · 中文 README

**本地视觉化 AI 上下文库：集中管理可复用的链接/文件/提示**

StashDock 是运行在用户本机的上下文资料库应用：把网页链接、本地文件与提示/规则卡片化保存，支持网格/列表浏览、全文搜索、标签与收藏管理。通过 ChatGPT 侧边栏插件、DeepSeek Harness 插件、Chrome 扩展（保存页面）与 MCP/Skills 接口，将选定引用插入 AI 对话或供模型检索。数据存本地 SQLite（FTS5），不自动同步。桌面版提供 Windows 安装包与 macOS DMG。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ChatGPT/DeepSeek 插件侧边栏直接插入引用到对话
- 通过 MCP 与 Skills 暴露引用检索、保存、标签整理工具
- Chrome 扩展捕获页面链接、可读内容与封面，保存前可编辑
- 本地 SQLite+FTS5 存储，跨应用共享同一本地库

## 适用场景

- 把分散在书签、文件夹和历史聊天里的素材集中成项目资料库
- 在与 AI 对话时快速拖入或插入已保存的引用
- 让 agent 通过 MCP 检索并整理个人参考资料

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L31: StashDock brings that context into one personal library on your computer.
> L78: StashDock exposes library tools through the Model Context Protocol (MCP) and
> L122: |Desktop application|Tauri 2 and Rust, with native Windows and macOS integrations|

## 星数曲线

```mermaid
xychart-beta
    title "StashDock/StashDock 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 783 --> 1248
    line [821, 851, 883, 912, 940, 963, 996, 1015, 1030, 1053, 1077, 1099, 1086, 1113, 1169, 1200, 1199, 1201, 1202, 1209, 1205, 1206, 1207, 1210, 1210]
```

2026-12-02 821 → 2026-12-31 1,210（+389）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c33736007f6e` · [字段定义](../../DATASET.md)*
