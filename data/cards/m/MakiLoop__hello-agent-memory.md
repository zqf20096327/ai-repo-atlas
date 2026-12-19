# MakiLoop/hello-agent-memory

⭐ 96 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/MakiLoop/hello-agent-memory) · [官网](https://makiloop.github.io/hello-agent-memory/) · 个人维护 · 中文 README

**面向 Agent 开发者的开源记忆系统图解电子书，配实验**

由个人作者从 LINUX DO 论坛两篇长文整理而成的开源技术电子书，中英双语。上篇从认知科学讲 Agent 记忆分类，下篇提出四组件三数据流的通用分析框架，并拆解 MemGPT/Letta、Mem0、Zep、Claude Code 等系统的设计取舍。提供在线阅读、PDF、介绍视频与五个配套 Python 实验（3.10+，仅用标准库），实验支持配置 OpenAI 兼容接口实时调用模型，未配置时回放录制回复。正文与插图采用 CC BY-NC-SA 4.0，代码为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四组件（写入器/存储索引/管理器/检索器）与三条数据流的分析框架
- 五个配套实验：上下文管理、从零搭记忆系统、评测等，仅依赖 Python 标准库
- 拆解 MemGPT/Letta、Mem0、Zep、Claude Code、ChatGPT 等记忆设计
- 覆盖 LoCoMo、LongMemEval、MemoryAgentBench 等评测基准

## 适用场景

- 开发 Agent 应用前系统学习长期记忆的原理与设计
- 用四组件框架拆解和比较现有记忆系统
- 借助配套实验动手实现记忆系统并做小评测

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: 这是一份系统介绍 Agent 记忆的图解式中英文学习指南。它从认知科学中的记忆分类讲起，厘清记忆与上下文、RAG 等概念之间的关系；再给出一套通用的工程框架，用它拆解当下有代表性的记忆系统；最后讨论如何评价、如何设计一个记忆系统。
> L86: ## 动手实验与学习资料
> L88: 本书共有五个配套实验，实验内容与书中章节相对应。实验运行要求 Python 3.10 及以上，只用标准库即可。实验中的记忆提取、冲突判断、归纳、相关性打分和作答由大模型完成：未配置模型时，程序回放仓库中录制的模型回复进行演示；在 

## 星数曲线

```mermaid
xychart-beta
    title "MakiLoop/hello-agent-memory 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 17 --> 103
    line [24, 58, 86, 87, 93, 96]
```

2026-12-13 24 → 2026-12-19 96（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ec55b0f10983` · [字段定义](../../DATASET.md)*
