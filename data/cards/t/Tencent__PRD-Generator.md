# Tencent/PRD-Generator

⭐ 10 · Python · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/Tencent/PRD-Generator) · 组织维护 · 中文 README

**AI 技能：一句话需求生成 PRD 与可点击原型**

以 SKILL.md 技能形式安装到支持该格式的 AI 工具（如 Claude Code、CodeBuddy）中使用的 AI agent 技能：输入一行需求，经 3 次确认生成 PRD 文档、可点击 HTML 原型、页面截图与流程图，并支持修订与发布 demo。运行需 Python 3.8+、Playwright 截图组件、macOS/Linux；中英文跟随对话语言；默认打包离线 demo.html 交付，GitHub Pages 为可选发布方式，全程无需账号或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句话需求生成 PRD + 可点击原型 + 截图 + 流程图
- 4 种视觉风格，文本与截图自动保持一致
- 离线 demo.html 打包交付，无需账号或 API key
- 中英文全程跟随起始语言，支持 5 类产品形态

## 适用场景

- 产品经理快速起草小程序/H5/后台系统的 PRD 和原型
- 把零散需求笔记整理成结构化 PRD 文档
- 给评审方交付可离线打开的交互原型 demo

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: > Say "Write a PRD for …" plus a one-line requirement, confirm 3 steps, and get a **PRD document + a clickable inter
> L54: **Runtime**: Python 3.8+, the page-screenshot component, macOS / Linux. A CJK font is needed only for Chinese proje
> L84: **Which product types are supported?** Mini programs, H5, apps, admin systems and API / services (API products have

## 星数曲线

```mermaid
xychart-beta
    title "Tencent/PRD-Generator 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 11
    line [5, 6, 7, 8, 9, 10, 10]
```

2026-12-04 5 → 2027-01-02 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `9168dae8ba2e` · [字段定义](../../DATASET.md)*
