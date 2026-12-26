# RaymonDev/AI-Reddit-Profiler

⭐ 13 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/RaymonDev/AI-Reddit-Profiler) · 个人维护

**本地 LLM 分析 Reddit 用户画像的研究工具**

Python 命令行工具：给定 Reddit 用户名，通过 Reddit API（praw）抓取帖子、评论、karma、奖杯等公开数据，统计部分由 Python 计算，文本分析由本地 Ollama 模型生成结构化画像（身份、行为、心理特征）。每条引用会在原文中核验，带置信度校准与缓存续读。输出终端、Markdown 与 JSON 报告。面向社交媒体研究者与分析师，README 声明仅读取公开数据并给出负责任使用条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引用逐条核验：虚构引用被丢弃，无证明力的真实引用也被丢弃
- 统计数字（活动、时区、年龄线索、语言、热门 subreddit）在 Python 中计算，不依赖 LLM
- 完全本地运行：配合任意 Ollama 聊天模型，无云端 LLM 与 API 费用
- 交互式控制台与一次性 CLI，报告支持任意语言

## 适用场景

- 研究人员分析 Reddit 用户的公开活动与兴趣分布
- 授权调查中收集社交媒体证据
- 检验自己的账号公开暴露了哪些信息

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Give it a Reddit username. Get an evidence-based profile, written by an LLM that runs on your own machine.**
> L17: - **The AI is 100% local.** Works with any Ollama chat model. No cloud LLM, no API bill.

## 星数曲线

```mermaid
xychart-beta
    title "RaymonDev/AI-Reddit-Profiler 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-21 13 → 2026-12-26 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `82ae940c7a9f` · [字段定义](../../DATASET.md)*
