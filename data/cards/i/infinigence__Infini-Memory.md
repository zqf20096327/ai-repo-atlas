# infinigence/Infini-Memory

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/infinigence/Infini-Memory) · 组织维护 · 中文 README

**将 LLM agent 记忆组织为主题化 Markdown 文档的持久记忆架构**

提供基于文本的持久记忆管理器：把事实、偏好与事件按主题写入 Markdown 文档，更新时通读相关文档全文以处理冲突，条目链接回原始对话供后续追溯。仓库还包含子项目 mem-sense，支持文本与图像联合检索，可对放大裁剪图与原图对比查看细节。要求 Python 3.13+，Apache 2.0 许可，附论文引用信息。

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

- 按主题组织记忆为 Markdown 文本文档
- 更新时通读相关文档以解决冲突
- 条目链接回原始对话供追溯
- mem-sense 支持文本与图像联合记忆检索

## 适用场景

- 为 LLM agent 构建可维护的长期记忆
- 需要追溯记忆条目来源对话的场景
- 在同类照片中检索含特定细节的图像

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L15: |**InfiniMemory** Memory manager|Organizes facts, preferences, and events into Markdown documents by topic. It revi
> L26:       title={InfiniMemory: Maintainable Topic Documents for Long-Term LLM Agent Memory},

## 星数曲线

```mermaid
xychart-beta
    title "infinigence/Infini-Memory 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-27 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `64240831c675` · [字段定义](../../DATASET.md)*
