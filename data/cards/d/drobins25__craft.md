# drobins25/craft

⭐ 86 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/drobins25/craft) · [官网](https://darinbuilds.com/projects/craft-platform) · 个人维护

**Claude Code 插件：以产品问题驱动功能的规划、构建与测试**

一个 Claude Code 插件：先提出产品层面的问题再推导技术方案，将功能按故事规划、构建并测试。核心机制包括写入门（在未开通道前 Claude 的 Write/Edit 文件工具被拦截，代码保持只读）、决策卡与设计令牌记忆、Taste Engine（把批准的样式沉淀为 design tokens 并在后续构建中校验）、QA 自动归档缺陷、Notebook 跨会话项目记忆。通过 Claude Code 插件市场安装，仅作用于已用 craft 初始化的项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Write Gate：批准前代码库只读，Claude 的文件编辑工具被拦截
- Taste Engine：将批准的设计沉淀为 design tokens，每次构建前自动校验
- Mockup Funnel 与 Annotate：在运行中的页面上打点评论并实时看到改动
- Notebook：想法/待办/笔记三类带日期的项目记忆，跨会话保留

## 适用场景

- 在不放手写权限的前提下让 AI 规划并实现新功能
- 在浏览器里对运行中的页面打点评论并迭代视觉效果
- 把设计决策与偏好积累为团队可复用的设计令牌
- 跨会话记录想法与待办并自动关联到相关任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: Craft is a Claude Code plugin that asks you the product questions and works out the technical ones. Features get pl
> L34: claude plugin marketplace add drobins25/craft

## 星数曲线

```mermaid
xychart-beta
    title "drobins25/craft 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-23"]
    y-axis "stars" 73 --> 87
    line [74, 81, 85, 86, 86]
```

2026-11-24 74 → 2026-12-23 86（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5ca64c5402c1` · [字段定义](../../DATASET.md)*
