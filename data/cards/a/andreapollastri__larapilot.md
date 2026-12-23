# andreapollastri/larapilot

⭐ 29 · PHP · MIT · 推送 2026-12-13 · [GitHub](https://github.com/andreapollastri/larapilot) · 个人维护

**给 Laravel 开发团队的 AI 编码 spec 驱动工作流包**

一个开源 Laravel 包（MIT 许可），把产品想法转成 PRD、可见的用户故事、逐步骤的计划，并让 AI agent 逐任务写代码、用测试证明每个验收标准。工作流状态以文件形式存于仓库 .larapilot/ 目录，应用在 /larapilot 提供仪表盘（看板、甘特图、路线图、经济对比、Agent 页面）。三层机制：编辑器中的 skills、负责写入的 Artisan 命令、供 agent 读取 backlog 与诊断的 MCP 服务器。通过 Laravel Boost 工作，需 PHP/Composer 环境，依赖 Larastan 与 Pint 作为质量门。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 29 个 skills 与 Artisan 命令驱动 PRD→故事→计划→实现→验证→发布流程
- MCP 服务器让 agent 在对话中读取 backlog、规格与诊断
- /larapilot 仪表盘提供看板、甘特图、路线图与四种角色
- larapilot:verify 将测试与 EARS 验收标准一一映射

## 适用场景

- 用 AI agent 按规格逐步开发 Laravel 应用的团队
- 让客户通过公开路线图链接查看项目进度
- 重写遗留系统到 Laravel 时先做快照再分解故事

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: An open-source Laravel package that turns an idea into a **PRD**, **stories you can see**, a **plan** per story, co
> L39: Three layers, one job each: **skills** (`/larapilot-*`) drive the conversation in your editor; **Artisan commands**

## 星数曲线

```mermaid
xychart-beta
    title "andreapollastri/larapilot 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-12-03", "2026-12-19", "2026-12-23"]
    y-axis "stars" 23 --> 30
    line [24, 25, 26, 28, 29, 29]
```

2026-11-24 24 → 2026-12-23 29（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a1efd8e27e64` · [字段定义](../../DATASET.md)*
