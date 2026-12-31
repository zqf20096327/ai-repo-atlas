# viettranx/emree-app

⭐ 41 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/viettranx/emree-app) · [官网](https://emree.app) · 个人维护 · 中文 README

**离线本地 AI 桌面应用：办公聊天/翻译/纪要/报表/图像生成**

面向不想了解模型、显存和命令行的办公用户的开源桌面应用（Go + Wails + React）。启动时检测处理器、内存、显卡与磁盘空间，推荐并下载适配的模型，之后全程离线运行。功能包括可读写本地文件的聊天（PDF/Word/Excel 等）、Excel/CSV 一键生成报表（数字由代码计算）、18 个预设工作流（会议纪要、字幕、批量翻译、比稿等）、知识库、文生图与服装展示。界面提供英文与越南语。提供 macOS DMG、Windows 安装包、Ubuntu DEB 及脚本安装；图像生成需 NVIDIA 显卡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按本机硬件自动推荐/锁定可运行模型，支持 NVIDIA/AMD/Intel/Apple 显卡
- 18 个预设工作流，多模型按顺序执行，一次只加载一个大模型
- 报表场景中数字由代码计算而非模型生成
- 数据全部留在本地，无账号无遥测

## 适用场景

- 无网络环境下完成会议纪要和文档翻译
- 把销售/库存 Excel 表一键生成带图表的报告
- 用本地知识库管理自己的文档并提问

## 场景标签

`AI 助手` `图像生成` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L2:  Local AI for everyone. A free, open source desktop app that runs AI on your own computer: chat, translation, meetin
> L7: Emree is made for people who want to get office work done with AI and do not want to learn about models, graphics me

## 星数曲线

```mermaid
xychart-beta
    title "viettranx/emree-app 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 21 --> 42
    line [22, 36, 38, 41]
```

2026-12-27 22 → 2026-12-31 41（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2ae6d47027e3` · [字段定义](../../DATASET.md)*
