# addsumtech/slides_maker

⭐ 733 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/addsumtech/slides_maker) · [官网](https://slides.addsum.top) · 组织维护 · 中文 README

**在 Codex/Claude Code 中生成可编辑 PPTX 的 AI 技能**

slide-maker 是一个运行于支持 skills 的 AI 助手（Claude Code、Codex 等）的开源技能：输入论文、代码仓库、文档或主题，经访谈、内容规划、艺术指导、构建与渲染门控的多 agent 流程，生成可在 PowerPoint 中编辑的 PPTX，并附带 PDF 预览与生成脚本。内置 30 套模板（含两种配色与七种页面类型），支持原生图表、公式、演讲者备注与点击构建动画，交付前提供 fast/standard/thorough 三档独立评审，本地存储偏好记忆以支持后续修订。运行消耗用户的 AI 订阅或 API 额度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成原生可编辑 PPTX：文本框、形状与图表对象而非截图
- 多 agent 流水线与 actor–critic 评审循环，评审同意须引用具体审查记录
- 30 套模板与 6 种画布尺寸（16:9、4:3、1:1、3:4、9:16、A4）
- 支持对话式修订与版本历史，deck 由原始脚本重建

## 适用场景

- 把论文转成组会或答辩用的演示文稿
- 用课程笔记生成教学课件
- 从文档生成融资路演或产品发布幻灯片
- 沿用公司现有 PPTX 模板风格批量制版

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: slide-maker is an open-source AI skill for creating editable presentations. It runs in AI assistants that support s
> L224: |Any agent runtime|Claude Code, Codex and other agents run the same scripts; Codex runs get an extra delivery gate

## 星数曲线

```mermaid
xychart-beta
    title "addsumtech/slides_maker 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 660 --> 739
    line [666, 667, 668, 669, 673, 677, 679, 681, 684, 685, 686, 694, 699, 704, 709, 711, 715, 719, 721, 723, 724, 727, 730, 733, 733]
```

2026-11-12 666 → 2026-12-11 733（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `de2b80a76a87` · [字段定义](../../DATASET.md)*
