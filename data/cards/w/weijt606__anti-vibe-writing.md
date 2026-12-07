# weijt606/anti-vibe-writing

⭐ 138 · Shell · MIT · 推送 2026-12-06 · [GitHub](https://github.com/weijt606/anti-vibe-writing) · 个人维护 · 中文 README

**给 agent 用的去 AI 味写作技能：去除模板腔保留原意**

一组 markdown 规则文件（SKILL.md + references/ + assets/），作为 Claude Code、Codex 等可读文件的 agent 技能运行，对英文和中文草稿做最后一道编辑：移除模板化措辞、咨询腔、markdown 堆砌、em-dash 与模型残留标记（oaicite/turn0search0 等）。提供三种模式：默认 clean、可注入不规则质感的人味模式、以及基于用户真实样本文本建立声音档案的学习模式，并可叠加推文/微博/博客/播客/报告等场景预设。安装方式包括 Claude Code 插件、gh skill 命令或手动复制规则文件。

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

- 中英双语的 AI 痕迹清除规则集，含中文翻译腔与"赋能/打通"式套话模式
- 三种模式：clean、human-texture、learning（从用户样本学习个人声音）
- 推文/微博/博客/播客/报告五种场景预设
- 安装方式覆盖 Claude Code 插件、gh skill 命令、手动放置规则文件

## 适用场景

- 把明显 AI 味的中文推文改写成真人手打的感觉
- 发布前清理博客、公众号文章中的模型残留标记
- 用学习模式让系列内容保持个人声音一致
- 清理 README 和产品文档的过度结构化排版

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L14: An agent writing skill that removes the AI-generated feel from documents. Works in English and Chinese, with option
> L29: At its core this is just a set of markdown rules (`SKILL.md` + `references/` + `assets/`), not tied to any one agen

## 星数曲线

```mermaid
xychart-beta
    title "weijt606/anti-vibe-writing 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-25", "2026-12-04", "2026-12-07"]
    y-axis "stars" 122 --> 139
    line [123, 129, 131, 132, 134, 135, 136, 137, 138, 138]
```

2026-11-07 123 → 2026-12-07 138（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4bf218411917` · [字段定义](../../DATASET.md)*
