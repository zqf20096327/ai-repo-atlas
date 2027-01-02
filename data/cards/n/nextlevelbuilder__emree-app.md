# nextlevelbuilder/emree-app

⭐ 44 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/nextlevelbuilder/emree-app) · [官网](https://emree.app) · 组织维护

**给非技术用户的本地离线 AI 办公桌面应用**

免费的本地 AI 桌面应用：启动时检测处理器、内存、显卡与磁盘，推荐并下载适配的模型，之后完全离线运行。功能覆盖聊天（可读写文件）、Excel/CSV 报表生成（数字由代码计算）、翻译、18 个现成工作流（会议纪要、字幕、文档摘要与对比等）、知识库、图片生成与 TTS 朗读。面向不想接触模型/显存/命令行的办公用户，支持英语与越南语界面，提供 macOS/Windows/Ubuntu 安装包。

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

- 首次启动检测硬件并推荐适配模型，过大模型标锁并给出原因
- 18 个现成工作流，多模型串行执行且一次仅加载一个大模型
- 报表数字由代码计算而非模型生成，可导出网页/PDF
- 无账户、无遥测，数据全部留在本机

## 适用场景

- 让 AI 读取本地 PDF/Word/Excel 后编辑文件或写报表
- 会议录音转写并生成会议纪要
- 翻译 Word 文档并保留排版
- 为店铺生成营销图文与模特试装图

## 场景标签

`AI 助手` `图像生成` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L2:  Local AI for everyone. A free, open source desktop app that runs AI on your own computer: chat, translation, meetin
> L7: Emree is made for people who want to get office work done with AI and do not want to learn about models, graphics me
> L38: At the first start Emree finds the processor, memory, graphics card and free disk space, and offers models from sma

## 星数曲线

```mermaid
xychart-beta
    title "nextlevelbuilder/emree-app 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2027-01-01 44 → 2027-01-02 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `35978ed9e8f7` · [字段定义](../../DATASET.md)*
