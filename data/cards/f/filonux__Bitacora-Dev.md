# filonux/Bitacora-Dev

⭐ 43 · JavaScript · GPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/filonux/Bitacora-Dev) · [官网](https://filonux.github.io/Bitacora-Dev/) · 个人维护

**本地优先的项目开发日志本：记录做了什么及为什么**

单 HTML 文件运行的本地日志工具，运行在浏览器中，无需构建、安装或依赖。按项目组织版本、说明与笔记、决策、待办任务和 AI 对话，保存项目的演进路径与决策原因而非仅最终状态。AI 为可选功能：接入本地或云端模型提供摘要、版本对比、矛盾检测、改写等分析；无 AI 时历史、编辑、搜索、回退与项目管理仍可用。提供 window.BitacoraAPI（49 个操作）供脚本与 agent 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 HTML 文件运行，无构建、无安装、无依赖（打开 script/bitacora-dev.html 即用）
- 项目级历史：版本树分离里程碑与递增工作，支持回退且保留历史
- 可选 AI：摘要、版本对比、矛盾检测、待办管理，支持本地与云端 provider
- window.BitacoraAPI 49 个操作供 agent/脚本调用，agent bridge 可读写日志并向助手提问

## 适用场景

- 记录软件开发过程中每个版本的决策原因与遗留问题
- 为论文、设计、文档等需要保留演进过程的非软件项目管理历史
- 让本地小模型分析项目长历史并生成变更分析

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L9: A logbook for projects that change over time: it saves what you did and why, not just the final state. It runs in th
> L76: - **Optional, contextual AI.** It works from the recorded history — summarizing, comparing versions, detecting cont
> L78: - **A single file.** No build, no installation and no dependencies to manage: open `script/bitacora-dev.html`.

## 星数曲线

```mermaid
xychart-beta
    title "filonux/Bitacora-Dev 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 33 --> 44
    line [34, 36, 37, 38, 39, 40, 41, 42, 43, 43]
```

2026-12-03 34 → 2027-01-02 43（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3720241a93f6` · [字段定义](../../DATASET.md)*
