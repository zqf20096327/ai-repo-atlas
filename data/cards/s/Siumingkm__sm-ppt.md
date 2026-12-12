# Siumingkm/sm-ppt

⭐ 3 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Siumingkm/sm-ppt) · 个人维护 · 中文 README

**给 AI Agent 用的讲稿到 PPT 制作技能，五道闸管控质量**

SM-PPT 是一个供 AI Agent 加载的演示文稿制作技能包，按「信息—故事—视觉—交互」四步方法论组织流程，通过 G1 参数、G2 框架、G3 讲稿、G4 大纲、G5 模板五个确认闸控制生成节奏，每个闸有交付物与通过标准。提供讲稿与大纲两条入口及已有 PPTX 的审计改造线，附带时长字数换算脚本 word_budget.py 与清单复核脚本 deck_check.py，含 5 页脱敏样张。安装方式为将文件夹放入 agent 的 skills 目录；平台无关，执行章节示例为飞书幻灯片。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四步方法论与五个确认闸，逐步交付物与通过标准
- 时长字数换算脚本 word_budget.py，支持五种体裁参数
- C 线支持已有 PPTX 的审计与改造，保留原文字与备注
- deck_check.py 对示例清单进行复核

## 适用场景

- 从主题或已有讲稿生成一套结构化的演示文稿
- 把已有 PPTX 交给 agent 审计并改造
- 估算不同体裁演讲的时长、字数与页数配额

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8: 一个给 AI Agent 用的演示文稿（PPT / 幻灯片）制作技能：**先把讲稿写对，再把页面做对。**
> L57: 把整个文件夹放进你的 skills 目录即可，例如：
> L66: `SKILL.md` 顶部的 `name` 与 `description` 是触发入口，`description` 里已经列全了该用的场景。

## 星数曲线

```mermaid
xychart-beta
    title "Siumingkm/sm-ppt 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b8a098276cc2` · [字段定义](../../DATASET.md)*
