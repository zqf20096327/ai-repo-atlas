# jasonzliang/caesar-agent

⭐ 23 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/jasonzliang/caesar-agent) · [官网](https://jasonzliang.github.io/caesar-agent/) · 个人维护

**开源自主研究 agent：图式网络探索与对抗式答案合成**

以 CLI 与 FastAPI+Next.js Web 界面提供的自主 AI 研究 agent：通过 Perceive–Think–Act 循环对网络做图式遍历，构建动态知识图，再以多草稿对抗式自修正合成带引用的研究报告，输出 JSON 运行日志与序列化知识图。面向需要开放式、跨学科深度研究的用户，使用自有 LLM API key 在本地运行，单次运行 10 分钟至 1.5 小时、按 preset 花费约 $0.8–$10；README 明确其不适用于快速事实查询或低延迟场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Perceive–Think–Act 图式探索循环与持久知识图
- 多草稿对抗式自修正合成最终 artifact
- arXiv 引文图遍历模式（Semantic Scholar 引文图）
- 支持 OpenAI/Anthropic/Google 及任意 OpenAI 兼容端点，按子系统配置模型

## 适用场景

- 跨学科假设生成与新颖联系探索
- 基于图的文献综述，发现论文间的张力与空白
- 技术或市场格局的深度竞争情报调研
- arXiv 论文引文图综述

## 场景标签

`知识图谱` `RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L19: **Caesar** is an autonomous AI research agent that navigates the web, reasons
> L20: over a dynamic knowledge graph, and synthesizes novel, grounded answers. In
> L45: caesar regular -q "your research question"

## 星数曲线

```mermaid
xychart-beta
    title "jasonzliang/caesar-agent 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-05", "2026-12-22"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-23 21 → 2026-12-22 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1a58275ade51` · [字段定义](../../DATASET.md)*
