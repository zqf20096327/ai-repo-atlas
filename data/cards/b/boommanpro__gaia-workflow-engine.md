# boommanpro/gaia-workflow-engine

⭐ 223 · Java · MIT · 推送 2026-11-28 · [GitHub](https://github.com/boommanpro/gaia-workflow-engine) · [官网](https://boommanpro.github.io/gaia-workflow-engine/) · 个人维护 · 中文 README

**可视化 AI 工作流编排平台：画布或对话建流、本地运行**

基于 flowgram.ai 与 Java 服务端的工作流编排平台：在无限画布上拖拽节点（LLM 调用、代码执行、HTTP 请求、条件分支、循环）搭建 AI 流程，支持侧栏对话由 AI 自动规划并创建节点连线、节点单测与整流试运行、cron 定时触发、版本记录与 diff 回滚。SQLite 单文件存储，模型端点由用户自配 OpenAI 兼容网关；内置 MCP 服务端供外部 Coding Agent 接入建流。交付形式含 Docker Compose、macOS 桌面版与源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 画布拖拽编排：LLM/代码/HTTP/条件分支/循环节点，节点单测与整流试运行
- 对话式建流：AI 分步规划并自动创建节点与连线，执行轨迹可查
- 内置 MCP 服务端，外部 Agent（如 Claude Code）可直接在画布上增量建流
- SQLite 本地存储 + cron 定时触发 + 版本 diff 与回滚

## 适用场景

- 把抓数据→喂 AI→整理格式的重复链路拖成工作流一键复跑
- 不写前端给团队做 AI 小工具
- 本地私有化部署、自选模型端点跑编排流程
- 让 Coding Agent 把搭建过程沉淀成可复用工作流

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: 开源可视化 AI 工作流引擎 · 画布编排 × 对话生成 × 本地运行
> L37: 无限画布上自由缩放、拖拽、连线。LLM 调用、代码执行、HTTP 请求、条件分支、循环——常用的积木都在节点面板里。
> L75: > 无论哪种方式，跑通 AI 建流的最后一步相同：在 **管理 → 配置 → 模型配置** 填写一个 OpenAI 兼容端点（API Host / API Key / 模型名），保存即时生效，无需重启。默认执行引擎为内置 Agen

## 星数曲线

```mermaid
xychart-beta
    title "boommanpro/gaia-workflow-engine 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-29"]
    y-axis "stars" 215 --> 224
    line [216, 217, 216, 218, 220, 221, 223, 223]
```

2026-10-27 216 → 2026-11-29 223（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2dfb3bdeaf67` · [字段定义](../../DATASET.md)*
