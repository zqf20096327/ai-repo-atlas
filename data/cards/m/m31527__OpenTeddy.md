# m31527/OpenTeddy

⭐ 24 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/m31527/OpenTeddy) · [官网](https://openteddy.net/) · 个人维护 · 中文 README

**本地优先的桌面自动化 AI agent：规划-执行-验证循环**

开源本地优先 AI agent，接收目标后自动规划步骤并调用工具（shell、文件、Python、数据库、浏览器）执行桌面与数据自动化任务，产出后校验结果。默认经 Ollama 在本地运行 planner/executor 双模型，可选配置云厂商在本地失败时兜底升级。重复工作流可自动生成 Python 技能并经测试后转 ACTIVE。提供安装脚本、Web 仪表盘、CLI、REST Task API、定时任务、Telegram 与 MCP server 入口，macOS 附签名 .dmg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先：local-only 会话不调用云 API，云兜底需显式配置密钥
- planner→executor→交付物校验的 agent 循环，失败自动重试
- 重复任务自动生成 Python 技能，经 TESTING→ACTIVE 生命周期
- 统一内核支持 Web 仪表盘、CLI、REST API+SSE、定时任务、Telegram、MCP

## 适用场景

- 把 CSV/Excel/PDF 数据自动整理成带图表的 HTML 报告
- 在个人电脑上定时执行每日摘要等自动化工作流
- 通过浏览器扩展自动采集网页信息
- 把重复性工作沉淀为可复用的 Python 技能

## 场景标签

`AI 助手` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: An open-source, local-first AI agent for real work and reusable automation.
> L26: - **Local-first.** Planning and execution run on your own hardware through
> L36: - **One runtime, many doors.** Web dashboard, `openteddy` CLI, REST Task API

## 星数曲线

```mermaid
xychart-beta
    title "m31527/OpenTeddy 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-18 24 → 2026-12-19 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a855dca66e6d` · [字段定义](../../DATASET.md)*
