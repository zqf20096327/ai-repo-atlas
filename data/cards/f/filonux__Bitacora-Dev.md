# filonux/Bitacora-Dev

⭐ 36 · HTML · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/filonux/Bitacora-Dev) · [官网](https://filonux.github.io/Bitacora-Dev/) · 个人维护

**本地单文件项目开发日志本：记录做了什么与为什么**

一个运行在浏览器中的本地优先日志本工具，按项目/版本/说明与笔记/决策/待办/AI 会话组织记录，保存每次进展的缘由与过程而非仅最终状态。核心功能（历史、编辑、搜索、回退、项目管理）不依赖后端与 AI；AI 为可选功能，可接本地或云端提供方，用于摘要、版本对比、矛盾检测、待办管理与改写，并可通过 window.BitacoraAPI 的 49 个操作供 agent 操作界面。单一 HTML 文件，无需构建或安装，支持西英双语与 JSON/TXT/Markdown/DOCX/PDF 导入导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 HTML 文件运行于浏览器，无构建、无安装、无依赖（L78）
- window.BitacoraAPI 提供 49 个操作供 agent 与脚本调用，控件带 data-agent 与 aria-label
- 可选 AI：基于项目历史做摘要、版本对比、矛盾检测、待办管理与改写，支持本地/云端提供方
- 备份导出 JSON，可 AES-256 密码加密，支持导入恢复与撤销

## 适用场景

- 为软件项目记录每个版本改动的动机与遗留问题
- 为论文、小说、设计等非代码项目保留决策与演进过程
- 通过 API 让 agent 自动化日志的导出、备份、搜索等操作
- 离线环境下管理项目历史与待办任务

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
    x-axis ["2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-09", "2026-12-10"]
    y-axis "stars" 26 --> 37
    line [27, 28, 29, 30, 31, 32, 33, 34, 36, 36]
```

2026-11-11 27 → 2026-12-10 36（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `406840a72090` · [字段定义](../../DATASET.md)*
