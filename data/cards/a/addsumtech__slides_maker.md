# addsumtech/slides_maker

⭐ 777 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/addsumtech/slides_maker) · [官网](https://slides.addsumtech.com/) · 组织维护 · 中文 README

**把论文/代码/文档变成可编辑 PPTX 的 AI 助手技能**

一个安装到 Claude Code / Codex 等 AI 助手上的开源技能：输入论文、仓库、文档或仅一个主题，由助手规划内容、设计版式并生成原生可编辑的 .pptx（真实文本框、形状、图表而非截图），另交付 PDF、浏览器预览与演讲者备注。机制包括多 agent 角色分工、对成品文件的确定性检查（溢出/重叠/字体/对比度/数据溯源）、独立 critic 审阅循环（fast/standard/thorough/none 四档）、对话式重生成、本地记忆记录个人偏好。运行消耗用户自身的 AI 订阅或 API 额度；Windows 测试覆盖较少；二维公式布局可能渲染为图片。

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

- 生成原生可编辑 PPTX：文本框、形状、图表数值均可改
- 独立 critic 审阅循环，四档 review 级别（fast/standard/thorough/none）
- 38 套可复用设计模板，可复制 prompt 配合自己的素材使用
- 本地记忆：memory.py recall/forget 管理长期偏好

## 适用场景

- 把论文变成实验室组会或答辩演示文稿
- 给新同事介绍代码库的架构与主流程
- 套用模板库的版式快速生成品牌风格一致的 deck

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12: slide-maker is an open-source skill for the AI assistant you already use. Give it a paper, a repository, a document
> L144: |Multi-agent roles|A content planner reads your material and proposes 2–3 competing story arcs (`arc_divergence.py
> L151: |Any agent runtime|Claude Code, Codex and other agents run the same scripts; Codex runs get an extra delivery gate

## 星数曲线

```mermaid
xychart-beta
    title "addsumtech/slides_maker 星数(近 24 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 705 --> 783
    line [711, 715, 719, 721, 723, 724, 727, 730, 733, 734, 736, 737, 739, 744, 747, 751, 754, 755, 757, 759, 768, 771, 774, 777]
```

2026-12-01 711 → 2026-12-31 777（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `83488c621c8a` · [字段定义](../../DATASET.md)*
