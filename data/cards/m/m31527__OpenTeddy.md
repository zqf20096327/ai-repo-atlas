# m31527/OpenTeddy

⭐ 24 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/m31527/OpenTeddy) · [官网](https://openteddy.net/) · 个人维护 · 中文 README

**本地优先的开源桌面自动化 AI agent，经 Ollama 运行**

面向想在本地跑智能体的个人用户：给出目标后由 planner 分解子任务、executor 以 function calling 调用 shell/文件/Python/浏览器/数据库等工具，并有交付校验与失败重试。规划与执行默认经 Ollama 在本地模型上运行，可配置云厂商作为失败步骤的回退；重复流程可自动生成 Python 技能并从 TESTING 升级到 ACTIVE。通过 Web 面板、CLI、REST API、定时任务、Telegram 与 MCP 接入，默认绑定 127.0.0.1，高危命令需确认。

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

- planner+executor 双模型架构，产出文件经交付校验不匹配则重试
- local-only 会话不调用云 API；hybrid 模式仅失败步骤升级到云端
- 重复流程自动生成 Python 技能并经测试升级为 ACTIVE
- Web 面板、CLI、REST Task API、定时任务、Telegram、MCP 同一内核

## 适用场景

- 本地分析 CSV/Excel 并生成带图表的 HTML 报告
- 把每天重复的数据整理流程固化成可复用技能
- 通过浏览器扩展自动读取网页收集信息
- 定时任务每日自动汇总并推送结果

## 场景标签

`浏览器自动化` `GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L9: An open-source, local-first AI agent for real work and reusable automation.
> L19: OpenTeddy is not a chat window. You give it a goal — *"analyse this CSV and
> L30: - **Local-first.** Planning and execution run on your own hardware through

## 星数曲线

```mermaid
xychart-beta
    title "m31527/OpenTeddy 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-18 24 → 2026-12-25 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c24cb1069095` · [字段定义](../../DATASET.md)*
