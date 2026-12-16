# Nigh/show-me-the-story

⭐ 668 · Go · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Nigh/show-me-the-story) · 个人维护 · 中文 README

**给小说作者的单文件本地 AI 长篇小说写作应用**

以单个 Go 可执行文件（<5 MB）+ 浏览器界面运行的自托管长篇小说写作工具：连接用户自配的 OpenAI 兼容模型服务，完成设定管理、批量大纲生成与评审、章节起草、段落编辑与定向修订、事实抽取与伏笔跟踪、全书校对与文本/大纲/报告导出。支持中英文项目、多项目与本地持久化，数据存储在本地目录并可通过 ZIP 备份/恢复；一致性检查仅基于故事上下文，不做在线检索，作者仍需审阅模型输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个可执行文件内嵌前端与内置技能，本地运行并持久化
- 批量大纲规划、评审建议带证据与前后对照，可逐条或全部接受
- 抽取事实并带来源引用，支持设定变更提案与伏笔追踪
- 对话式助手与 search_project 按关键词检索已存设定

## 适用场景

- 从一个想法开始规划并逐章生成整部长篇小说
- 导入已有作品继续写作或创建续作
- 对成稿进行校对、生成锚定报告并导出备份

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: A local application for writing long fiction with AI. One executable and a browser interface connect to an OpenAI-co
> L29: 5. In Outline, enter a synopsis and chapter count (1–36) for the first batch. Generate and review it. Suggestions s
> L61: - Extracted facts with source references, setting-change proposals, and foreshadow tracking.

## 星数曲线

```mermaid
xychart-beta
    title "Nigh/show-me-the-story 星数(近 17 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 646 --> 670
    line [648, 649, 650, 651, 649, 652, 655, 656, 658, 660, 662, 663, 665, 666, 667, 668, 668]
```

2026-11-17 648 → 2026-12-16 668（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `1681a2859c85` · [字段定义](../../DATASET.md)*
