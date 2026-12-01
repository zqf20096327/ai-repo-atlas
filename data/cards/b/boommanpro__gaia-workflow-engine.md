# boommanpro/gaia-workflow-engine

⭐ 223 · Java · MIT · 推送 2026-11-29 · [GitHub](https://github.com/boommanpro/gaia-workflow-engine) · [官网](https://boommanpro.github.io/gaia-workflow-engine/) · 组织维护 · 中文 README

**给开发者和团队的可视化 AI 工作流编排引擎**

基于 flowgram.ai 与 Java（Spring Boot）的开源工作流平台：无限画布上拖拽创建 LLM 调用、代码执行、HTTP 请求、条件分支、循环等节点，支持单节点测试、整流试运行、cron 定时触发与版本 diff 回滚。侧栏对话可让 AI 分步规划并自动建流；内置 MCP 服务端使外部 Coding Agent 能增量构建工作流，保存版本由用户确认。数据以 SQLite 单文件本地存储，模型端点由用户自填 OpenAI 兼容地址；SQLite 不支持多写实例水平扩容。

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

- 无限画布拖拽编排，节点单测与整流试运行实时可见
- 对话式 AI 建流：分步规划、自动创建节点与连线，执行轨迹可查
- 内置 MCP 服务端，Claude Code 等外部 Agent 可远程建流
- 版本自动记录、任意两版 diff 对比、cron 定时自动化

## 适用场景

- 把抓数据→AI 处理→整理格式的重复链路拖成工作流一键复跑
- 为团队搭建 AI 小工具，不需要写前端
- 私有化部署，数据存在自己服务器上并自选模型端点
- 让 Coding Agent 把临时方案沉淀成可复用的流程

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7: 开源可视化 AI 工作流引擎 · 画布编排 × 对话生成 × 本地运行
> L9: 基于 flowgram.ai · MIT
> L75: > 无论哪种方式，跑通 AI 建流的最后一步相同：在 **管理 → 配置 → 模型配置** 填写一个 OpenAI 兼容端点（API Host / API Key / 模型名），保存即时生效，无需重启。默认执行引擎为内置 Agen

## 星数曲线

```mermaid
xychart-beta
    title "boommanpro/gaia-workflow-engine 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-12-01"]
    y-axis "stars" 215 --> 224
    line [216, 217, 216, 218, 220, 221, 223, 223]
```

2026-10-29 216 → 2026-12-01 223（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c94f394b8252` · [字段定义](../../DATASET.md)*
