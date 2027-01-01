# Vinist123/zhuling

⭐ 75 · Java · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Vinist123/zhuling) · [官网](https://blog.csdn.net/vinist/article/details/163280950) · 个人维护 · 中文 README

**Java 开发者的零配置 AI Agent 开发脚手架**

基于 SpringBoot 4.1、Spring AI 2.0 与 DDD 六边形架构的 Java Agent 开发框架：用户编写一份 YAML 配置即可注册多 Agent，运行时提供同步与 SSE 流式对话接口、多轮会话记忆与 MySQL/PostgreSQL 持久化、MCP 工具调用（Local/SSE/Stdio）与 Skills 脚本包加载。内置单 Agent ReAct 执行内核、Token 统计与 Trace ID 等可观测能力，附带浏览器直接打开的对话工作台 UI。要求 JDK 21+、Maven 3.8+，源码编译后以 jar 运行。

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

- 一份 YAML 定义并启动 Agent，支持多 Agent 独立注册与运行时隔离
- MCP 工具调用支持 Local / SSE / Stdio 三种模式，@Tool 注解暴露 Java 本地工具
- ReAct 执行内核输出 thought → act → observe 步骤级轨迹事件
- 离线轨迹回放评测基线，不依赖真实 LLM、网络或数据库

## 适用场景

- 在 Java/Spring 技术栈中快速搭建对话 Agent 服务
- 为业务系统接入 MCP 工具调用与多 Agent 管理
- 需要 Token 统计、Trace 与工具遥测的 Agent 运维场景
- 对 Agent 行为变化做离线评测回归

## 场景标签

`Agent 框架` `多智能体` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: > 铸造 AI 灵魂 —— 基于 SpringBoot 4.1 + Spring AI 2.0 + DDD 六边形架构的 AI Agent 开发脚手架
> L16: 铸灵（ZhuLing）帮助 Java 开发者**零代码启动 Agent 应用**。只需编写一份 YAML 配置文件，即可获得：

## 星数曲线

```mermaid
xychart-beta
    title "Vinist123/zhuling 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-10", "2026-12-25", "2026-12-27", "2027-01-01"]
    y-axis "stars" 51 --> 77
    line [54, 53, 54, 55, 75, 75]
```

2026-12-03 54 → 2027-01-01 75（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4837d0758a6f` · [字段定义](../../DATASET.md)*
