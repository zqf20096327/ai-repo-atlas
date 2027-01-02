# khanak0509/briefready

⭐ 3 · TypeScript · 推送 2026-12-31 · [GitHub](https://github.com/khanak0509/briefready) · [官网](https://briefready-gilt-nine.vercel.app) · 组织维护 · 中文 README

**给自由职业者：把模糊客户消息转成逐句有引文的需求简报**

面向自由职业者的网页工具：粘贴客户的模糊需求消息，输出一份简报，其中每条 Confirmed 决策都附客户原文引文，其余标注 To be confirmed 并生成应追问的问题。机制上采用

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型只做建议，代码用精确匹配校验引文，不命中即拒绝或降级为 Unclear
- 规则兜底模式：模型不可用时仍可运行并在界面提示
- 支持英语、Hinglish、天城体印地语，提供手机端与 ⌘K 快捷操作
- 提供 40 条标注消息的评测脚本与 590+ 项测试，可离线复现

## 适用场景

- 接单前把客户的模糊消息整理成可确认的需求简报
- 生成按影响排序的追问清单并复制到 WhatsApp 发给客户
- 导出 Markdown 或 PDF 简报留档

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8: > BriefReady turns that message into a brief where **every Confirmed point is quoted from the client**, and everythi
> L63: ## How it works: the model suggests, our code decides
> L69: - **rejects** any quote that is not in the text (exact matching, **no fuzzy matching**, on purpose),

## 星数曲线

```mermaid
xychart-beta
    title "khanak0509/briefready 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8fc4bf9560b8` · [字段定义](../../DATASET.md)*
