# ilien-dev/quiron

⭐ 69 · Python · AGPL-3.0 · 推送 2026-11-19 · [GitHub](https://github.com/ilien-dev/quiron) · [官网](https://quiron.ilien.dev/) · 个人维护

**给 Claude Code 等代理的 AI 文本人性化改写技能**

一个安装到 Claude Code、Codex、Cursor 等 agent 的 skill：把聊天模型起草的文本按 33 条 AI 写作特征清单改写，再用 Python 脚本测量 23 项频率指标，与 ChatGPT 出现前的人类写作基线区间对比，输出每项指标是否落入人类区间。基线来自 dev.to 文章、WritingPrompts 故事等语料，覆盖博客、小说、西语等语域；仅依赖 Python 3 标准库，无需 API key。README 声明它不针对基于 token 概率的 AI 检测器，并限制用于内部文本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 33 条 AI 写作特征清单驱动改写
- 23 项指标脚本测量并与 ChatGPT 前人类基线对比
- 仅依赖 Python 3 标准库，无需 API key
- 支持博客、小说、西班牙语及 YouTube 脚本等语域基线

## 适用场景

- 把自己团队的技术文档或博客草稿改写得更易读
- 检测文档中残留的 AI 写作特征而不改写
- 用 aimeter.py 单独测量文本与人类写作区间的差距

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7:  A skill for Claude Code, Codex and Cursor that rewrites a chatbot's draft so it reads like a person wrote it,
> L8:  then measures the result against real human writing instead of trusting a hunch.
> L17: ChatGPT. It rewrites the prose, then measures the result. You get the rewrite and a

## 星数曲线

```mermaid
xychart-beta
    title "ilien-dev/quiron 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 59 --> 70
    line [60, 62, 60, 65, 66, 67, 68, 69, 69]
```

2026-10-27 60 → 2026-11-29 69（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ebcc8f228654` · [字段定义](../../DATASET.md)*
