# infinigence/Infini-Memory

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/infinigence/Infini-Memory) · 组织维护 · 中文 README

**为 LLM agent 提供可维护文本化长期记忆的架构**

InfiniMemory 是一套基于文本的持久记忆架构，将 LLM agent 的记忆组织为按主题划分的 Markdown 文档。包含两个子项目：infini-memory-manager 将事实、偏好与事件按主题写入文档，审阅相关文档全文以解决冲突更新，并将条目链接回原始对话以便追溯；mem-sense 提供多模态记忆，联合检索文本与图像，可在放大裁剪图与原图对照下读取细节。要求 Python 3.13+，Apache 2.0 许可，附 arXiv 论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆组织为按主题划分的 Markdown 文本文档
- 审阅相关文档全文以解决冲突更新，条目链接回原始对话
- mem-sense 支持文本与图像联合检索，可对照放大裁剪读取细节
- 提供 arXiv 论文与 BibTeX 引用

## 适用场景

- 为长期运行的 agent 保存可维护的记忆文档
- 在同一会话的相似照片中定位特定图像并读取细节

## 场景标签

`Agent 记忆` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L15: |**infini-memory-manager** Memory manager|Organizes facts, preferences, and events into Markdown documents by topic
> L26:       title={InfiniMemory: Maintainable Topic Documents for Long-Term LLM Agent Memory},

## 星数曲线

```mermaid
xychart-beta
    title "infinigence/Infini-Memory 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-28 20 → 2026-12-27 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `a0b44c49401b` · [字段定义](../../DATASET.md)*
