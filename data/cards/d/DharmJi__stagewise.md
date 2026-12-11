# DharmJi/stagewise

⭐ 3 · JavaScript · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/DharmJi/stagewise) · 个人维护

**给演讲者的本地演示问答引擎：扫码收集问题并基于幻灯片引用作答**

本地 Web 应用：上传 .pptx/.pdf/.docx/.md 等材料后抽取内容并构建可检索知识库，观众通过二维码打开移动端页面实时提交问题，应用从检索到的材料生成带幻灯片页码/章节引用的回答。提供实时问题速度、主题聚类与知识盲区分析及 copilot 建议，会话后自动生成摘要、FAQ、跟进邮件、LinkedIn 帖文等资产。默认使用本地接地回答引擎无需云端凭证，可选配置 OpenAI API key 用于最终措辞。通过 trycloudflare 隧道实现外网访问，仪表盘与上传仅限 localhost。托管云版本尚未上线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于上传材料的接地回答，答案附带幻灯片页码/文档章节引用
- 二维码驱动的零安装移动端提问页面，问题实时流入仪表盘
- 实时分析问题速度、主题热力图、知识盲区与 copilot 建议
- 会话后自动生成摘要、FAQ、跟进邮件、LinkedIn 帖文与博客草稿

## 适用场景

- meetup 演讲时让全场观众扫码实时提问
- 回答严格锚定在自己讲稿内容上，避免 AI 泛泛作答
- 实时发现观众在哪些主题上产生困惑
- 演讲结束后一键生成 FAQ 和社媒稿件

## 场景标签

`文档问答` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Stagewise is a local web application for presentation-aware audience Q&A. It
> L4: extracts uploaded session material, builds a searchable knowledge base, answers
> L13: - **Generic AI Hallucinations vs. Grounded Answers**: Standard AI chatbots often hallucinate or give generic answer

## 星数曲线

```mermaid
xychart-beta
    title "DharmJi/stagewise 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `d311d63915a2` · [字段定义](../../DATASET.md)*
