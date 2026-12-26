# warmsum/deepseek-harness-python-tutorial

⭐ 157 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/warmsum/deepseek-harness-python-tutorial) · 个人维护 · 中文 README

**用 16 章 Python 从零手写 DeepSeek Harness 的 Agent 教程**

这是一个 Python 教程项目（mini-harness），将 DeepSeek Harness（DSH，TypeScript 项目）的核心架构拆解为 16 个可独立运行的 Python 章节，覆盖流式消息组装、工具调用、事件溯源 Session、上下文工程（外存/剪枝/摘要）、文件补丁、权限审批、技能按需加载、程序化工具调用（PTC）、子智能体与 mini-Cordis 插件内核。章节运行方式分三类：调用 DeepSeek API、纯本地、本地+API。读者只需基础 Python 能力，无需 TypeScript 或 Agent 框架背景；运行需 Python 3.11+、uv 管理环境，运行时仅依赖 httpx、httpx-sse、python-dotenv。教程对齐 DSH 预发布版本 dsh-v0.2.3-alpha.4，不覆盖官方产品的桌面/Web 界面、多模态、IM 连接器与沙箱包装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 16 个章节均为自包含、可独立运行的 Python 代码
- 覆盖 Agent Loop、Session 持久化、上下文工程、插件内核等 Harness 核心机制
- 每章附官方 DSH 源码逐章对照索引（对齐 dsh-v0.2.3-alpha.4）
- 第 15 章插件内核可纯本地运行，无需 API Key

## 适用场景

- 跟着教程从零理解 Agent Harness 的内部实现机制
- 用可运行章节实验流式输出、工具调用与上下文管理
- 以 Python 对照学习 DeepSeek Harness 的官方源码结构

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3:  mini-harness：用 Python 从零手写 DeepSeek Harness
> L13: 调一次大模型 API 只需要二十行代码，但把模型变成能持续完成真实工程任务的智能体，难点全在 API 外面：流式分片怎样聚合成不可变历史？模型陷入重复调工具死循环怎么办？上下文快装满时先外存、先剪枝还是先摘要？文件编辑怎样兼顾精确
> L15: DeepSeek Harness（简称 DSH）用 TypeScript 给出了这套问题的完整工程答案。mini-harness 把它的核心架构、数据流和生命周期拆成 16 个由浅入深的 Python 章节——不依赖黑盒教学框架，

## 星数曲线

```mermaid
xychart-beta
    title "warmsum/deepseek-harness-python-tutorial 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 151 --> 163
    line [152, 153, 155, 156, 158, 160, 161, 162, 153, 154, 153, 155, 156, 157, 157]
```

2026-11-27 152 → 2026-12-26 157（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6f666d2cc7f8` · [字段定义](../../DATASET.md)*
