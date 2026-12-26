# tchivs/gsd-omp

⭐ 23 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tchivs/gsd-omp) · [官网](https://github.com/tchivs/gsd-omp#readme) · 个人维护

**面向 GSD 编排系统的 Oh My Pi 宿主插件，提供斜杠命令与代理投影**

独立维护的第三方 Oh My Pi 宿主插件，通过 Host-Integration SDK 协议版本 1 将 OMP 的扩展、命令、事件、任务和文件系统接口绑定到 GSD Embeddable Orchestration System。安装后向 OMP 投影托管的扩展、代理与技能，注册 39 个核心斜杠命令和 gsd_invoke 工具，覆盖项目初始化、阶段规划、执行验证、质量审计到发布回滚的全生命周期。在支持 Goal Mode 的宿主上可选镜像目标状态；模型路由声明为 passive，以 OMP 为模型权威。要求 Node.js 24+ 与 GSD Core 1.25.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 注册 39 个斜杠命令与 gsd_invoke 工具，覆盖项目全生命周期
- 通过 SDK 协议 v1 绑定 OMP 原生扩展、命令、事件、任务与文件系统接口
- 可选 Goal Mode 状态镜像（目标、状态、token 预算）
- 模型路由为 passive 模式，OMP 是模型权威

## 适用场景

- 在 Oh My Pi 中使用斜杠命令驱动 GSD 的阶段规划与执行工作流
- 自动化执行 AI 编码代理的项目阶段推进与验证
- 用 gsd-omp doctor 校验插件安装与协议版本

## 场景标签

`工作流自动化` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L15: `gsd-omp` is an independently maintained Oh My Pi host plugin for the GSD Embeddable Orchestration System. It binds
> L69: The plugin registers 39 core slash commands and the `gsd_invoke` tool. OMP also receives any additional `gsd-*` ski
> L225: The plugin declares `modelMode: 'passive'`, meaning **OMP is the model authority and GSD defers**. This is intenti

## 星数曲线

```mermaid
xychart-beta
    title "tchivs/gsd-omp 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-17", "2026-12-26"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-27 21 → 2026-12-26 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `316173eaba14` · [字段定义](../../DATASET.md)*
