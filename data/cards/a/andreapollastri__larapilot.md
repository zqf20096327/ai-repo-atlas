# andreapollastri/larapilot

⭐ 29 · PHP · MIT · 推送 2026-12-24 · [GitHub](https://github.com/andreapollastri/larapilot) · 个人维护

**让 AI 代理按规格驱动流程写 Laravel 代码的工作流包**

开源 Laravel 包，把一个想法转为 PRD、可阅读的 stories、每个 story 的计划，再由用户的 AI 代理逐任务写代码并生成对应测试。三层机制：编辑器内 skills（/larapilot-*）驱动对话、Artisan 命令是唯一写入工作流的途径并拒绝非法步骤、MCP 服务器让代理中途读取 backlog/规格/搜索/诊断。每步落为 .larapilot/ 内的文件，应用在 /larapilot 提供仪表盘（看板、甘特图、路线图、验证映射），按 Laravel Boost 发布到 Claude Code、Cursor 等代理。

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

- 29 个 skill 覆盖发现/规格/计划/实现/发布/运维各阶段
- larapilot:verify 将测试与 EARS 验收标准一一映射，标准全绿才进入评审
- MCP 服务器支持代理在对话中读取 backlog、规格、搜索与诊断
- 仪表盘提供看板、依赖感知甘特图、SBOM/安全/错误等洞察页

## 适用场景

- 从零启动一个 Laravel 新项目并由 AI 代理逐 story 实现
- 为已有生产环境 Laravel 应用引入规格驱动流程
- 客户可通过公开路线图链接和 ext 角色查看进度

## 场景标签

`编码 Agent` `代码生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: An open-source Laravel package that turns an idea into a **PRD**, **stories you can see**, a **plan** per story, co
> L39: Three layers, one job each: **skills** (`/larapilot-*`) drive the conversation in your editor; **Artisan commands**

## 星数曲线

```mermaid
xychart-beta
    title "andreapollastri/larapilot 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-03", "2026-12-19", "2026-12-25"]
    y-axis "stars" 24 --> 30
    line [25, 26, 28, 29, 29]
```

2026-11-26 25 → 2026-12-25 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1c0ba6602980` · [字段定义](../../DATASET.md)*
