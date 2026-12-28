# Vinist123/zhuling

⭐ 75 · Java · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Vinist123/zhuling) · [官网](https://blog.csdn.net/vinist/article/details/163280950) · 个人维护 · 中文 README

**Java 开发者的零配置 AI Agent 开发框架：一份 YAML 启动 Agent**

面向 Java 开发者的 AI Agent 开发脚手架，基于 SpringBoot 4.1 + Spring AI 2.0 + DDD 六边形架构。通过编写 YAML 配置文件即可注册运行 Agent，提供多 Agent 运行时隔离、多轮会话记忆与 MySQL/PostgreSQL 持久化、MCP 工具调用（Local/SSE/Stdio）、Skills 脚本包、ReAct 执行内核、Token 统计与 Trace 可观测性，并内置纯静态对话工作台 UI。需 JDK 21+、Maven 3.8+，从源码编译运行；多模态支持尚在路线图中未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一份 YAML 配置注册 Agent，支持配置校验与启动失败提示
- 单 Agent ReAct 内核：thought → act → observe 多步执行与步骤轨迹
- MCP 工具调用（Local/SSE/Stdio）与 @Tool 注解的 Java 本地工具开发
- 可观测性：Token 统计、工具遥测、Trace ID、上下文占用比

## 适用场景

- 在 Java/Spring 技术栈中快速搭建 Agent 应用
- 为业务系统接入多个隔离运行的 Agent 与 Workflow
- 通过 MCP 或 @Tool 注解将业务函数暴露给 LLM 调用
- 调试时观察 ReAct 步骤轨迹、Token 消耗与工具遥测

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: > 铸造 AI 灵魂 —— 基于 SpringBoot 4.1 + Spring AI 2.0 + DDD 六边形架构的 AI Agent 开发脚手架
> L16: 铸灵（ZhuLing）帮助 Java 开发者**零代码启动 Agent 应用**。只需编写一份 YAML 配置文件，即可获得：
> L26: - ✅ **单 Agent ReAct 执行内核**（多步 `thought → act → observe`、过程级观测、实时步骤轨迹）

## 星数曲线

```mermaid
xychart-beta
    title "Vinist123/zhuling 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 50 --> 77
    line [52, 54, 53, 54, 55, 75, 75]
```

2026-11-29 52 → 2026-12-28 75（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `76a5786258b7` · [字段定义](../../DATASET.md)*
