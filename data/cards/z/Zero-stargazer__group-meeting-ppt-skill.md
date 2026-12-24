# Zero-stargazer/group-meeting-ppt-skill

⭐ 26 · Python · MIT · 推送 2026-11-09 · [GitHub](https://github.com/Zero-stargazer/group-meeting-ppt-skill) · 个人维护 · 中文 README

**给研究生从论文 PDF 自动生成中文组会汇报 PPT**

一个面向中文组会、文献汇报和 journal club 的 Codex Skill：读取论文 PDF 全文与主图，按证据链组织研究问题、方法、结论与讨论问题，生成已填充且可编辑的 PPTX，并附带事实核对清单；页数由论文图表链与汇报时长决定而非固定模板。项目声明不伪造数据、引用或结论，产出若含原文没有的内容即视为无效。仓库包含 Skill 文件、环境自检脚本、测试与示例素材，可与 paper-triage-skill 通过交接文件配合使用。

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

- 输入论文 PDF 与汇报时长，生成可编辑的中文 PPTX 与事实核对清单
- 页数由论文图表链与汇报时长决定，不用空白页凑页数
- 图表保留图号与来源，支持与 paper-triage-skill 的交接文件衔接
- 交付前经过规格校验、全页渲染检查和溢出检测

## 适用场景

- 研一学生准备组会文献汇报初稿
- 硕博生做 journal club 汇报
- 本科毕设论文开题或结题汇报草稿生成
- 在 paper-triage-skill 筛选候选论文后生成汇报 PPT

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: `group-meeting-ppt-skill` 是一个面向中文组会、文献汇报和 journal club 的 Codex Skill。它会读取论文全文与主图，组织研究问题、方法、证据链、结论和讨论问题，并生成一份已填充的可编辑 
> L24:   → 读取全文与主图
> L26:   → 已填充、可编辑的 PPTX

## 星数曲线

```mermaid
xychart-beta
    title "Zero-stargazer/group-meeting-ppt-skill 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-23", "2026-12-24"]
    y-axis "stars" 19 --> 27
    line [20, 22, 23, 24, 23, 24, 25, 26, 26]
```

2026-11-25 20 → 2026-12-24 26（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `257765251269` · [字段定义](../../DATASET.md)*
