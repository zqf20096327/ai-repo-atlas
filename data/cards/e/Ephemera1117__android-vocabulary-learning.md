# Ephemera1117/android-vocabulary-learning

⭐ 10 · Kotlin · AGPL-3.0 · 推送 2026-10-16 · [GitHub](https://github.com/Ephemera1117/android-vocabulary-learning) · 个人维护 · 中文 README

**Android 背单词模块集成方案：给 AI 聊天前端加间隔重复学习功能**

从一个基于 Rikkahub 二改的 Android AI 聊天前端中提取的背单词模块集成方案，分两层提供：core/ 数据层（5 个 Entity、5 个 DAO、间隔重复/掌握度/积分/CSV 解析算法，仅依赖 Room 注解）可直接拷入任意 Android 项目；docs/ 教程覆盖业务逻辑层、学习队列与可选 AI 对话窗口的接入，不提供完整源文件。附零依赖 Node 词表转换脚本与踩坑记录。仓库本身不可安装为独立 App，需自有 Android 项目集成。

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

- core/ 数据层仅依赖 Room 注解，可拷入任意 Android 项目
- 8 档掌握度间隔复习（4 小时到 60 天）与多次认对毕业机制
- 可选 AI 对话窗口注入学习进度快照与当前卡片
- 17 条实机踩坑记录与零依赖 Node 词表转换脚本

## 适用场景

- 给自建或二改的 Android AI 聊天前端加背单词功能
- 在任意 Android 项目中复用间隔重复数据结构与算法
- 把公开英语词表转成可导入的 CSV 词库

## 场景标签

 · 领域:教育/移动开发

## 证据(README 行号)

> L12: > 适用：Android AI 聊天前端（Rikkahub 二改 / 自建前端），或者任何想加个背单词功能的 Android 项目
> L123: - **AI 对话**（可选）—— 学单词时开一个窗口问问题，它会看到你的进度和当前这个词
> L199: **不是一个可以直接装到手机上的 App。** 开源的是数据层代码（`core/`）+ 集成教程（`docs/`）

## 星数曲线

```mermaid
xychart-beta
    title "Ephemera1117/android-vocabulary-learning 星数(近 5 点)"
    x-axis ["2026-10-22", "2026-12-10", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 6 --> 12
    line [7, 10, 11, 10, 10]
```

2026-10-22 7 → 2026-12-25 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `4c91c8fa524c` · [字段定义](../../DATASET.md)*
