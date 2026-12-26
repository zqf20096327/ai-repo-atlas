# Sakib2263/relvark-app

⭐ 5 · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Sakib2263/relvark-app) · [官网](https://thesakibhasan.com) · 个人维护

**一个桌面应用把多个 AI 编码模型组成团队分工跑任务**

Relvark 是一个桌面编排应用（前身为 Hivemind）：一个主模型把用户请求拆成带测试的小任务，分发给免费或低价模型执行，每个任务以本地测试通过为完成标准，失败或额度耗尽时切换到下一个模型。支持在 Claude Desktop/Claude Code/Codex/Cursor 等既有应用中作为工具接入（MCP），也可独立使用聊天与后台任务界面；含本地模型下载运行、用量统计、手机通过 Tailscale 访问。提供 Windows 安装包，Mac/Linux 有下载入口，个人使用免费（beta），非开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 主模型规划、工作者模型执行、本地测试判定完成的三段式任务流
- 按历史通过率与耗时自动排序模型，失败或限额自动交接下一模型
- 16 个工具供 Claude/Codex 等应用投递与跟踪任务（MCP）
- 本地 AI 按内存推荐并自动加载/卸载模型

## 适用场景

- 额度用尽或想少花钱时用免费模型分担编码任务
- 单人或小团队在后台并行跑多个编码作业
- 在 Claude Code/Codex 等工具里把任务外包给其他模型
- 在个人电脑上用本地模型处理不想外发的代码

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: One lead AI plans. Free and low-cost AIs do the typing. Tests check every result. You stay in charge.
> L19: Relvark turns the AI accounts you have, free ones included, into a team. A strong model makes the plan. Other model
> L126: ||One AI app (Claude Code, Codex)|Parallel agent apps (Conductor, Claude Squad, Vibe Kanban)|Model routers (OpenRo

## 星数曲线

```mermaid
xychart-beta
    title "Sakib2263/relvark-app 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-25 5 → 2026-12-26 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4950485691ea` · [字段定义](../../DATASET.md)*
