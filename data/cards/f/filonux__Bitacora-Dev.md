# filonux/Bitacora-Dev

⭐ 36 · HTML · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/filonux/Bitacora-Dev) · [官网](https://filonux.github.io/Bitacora-Dev/) · 个人维护

**单 HTML 文件的本地优先项目开发日志本，AI 可选**

一个记录项目演进过程的日志本应用：按项目-版本结构保存做了什么、为什么做、遗留事项与决策，支持版本树、回滚（不删历史）、任务管理与全文搜索。核心为单个 HTML 文件，浏览器本地运行，无构建与后端依赖，数据存浏览器并可导出加密 JSON 备份。AI 为可选功能：摘要、版本对比、矛盾检测、任务管理，可接本地（Ollama、LM Studio）或云端 provider；提供 window.BitacoraAPI（49 个操作）与 data-agent 属性供脚本/Agent 操作界面。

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

- 单 HTML 文件，无构建无安装，浏览器本地运行
- 版本树组织历史，回滚保留完整记录
- 可选 AI：摘要/版本对比/矛盾检测，支持本地与云端 provider
- window.BitacoraAPI 49 个操作供 Agent 与脚本调用

## 适用场景

- 为软件项目记录每次决策的动机与遗留问题
- 管理论文、文档、设计等非代码项目的演进
- 用低资源本地模型让 AI 助手代为操作日志本

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L9: A logbook for projects that change over time: it saves what you did and why, not just the final state. It runs in th
> L71: - **Optional, contextual AI.** It works from the recorded history — summarizing, comparing versions, detecting cont
> L73: - **A single file.** No build, no installation and no dependencies to manage: open `script/bitacora-dev.html`.

## 星数曲线

```mermaid
xychart-beta
    title "filonux/Bitacora-Dev 星数(近 9 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-09"]
    y-axis "stars" 26 --> 37
    line [27, 28, 29, 30, 31, 32, 33, 34, 36]
```

2026-11-10 27 → 2026-12-09 36（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c95054067873` · [字段定义](../../DATASET.md)*
