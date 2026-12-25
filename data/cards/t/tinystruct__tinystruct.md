# tinystruct/tinystruct

⭐ 368 · Java · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/tinystruct/tinystruct) · [官网](https://tinystruct.org) · 组织维护 · 中文 README

**面向 Web 与 CLI 的轻量 Java 框架，支持 AI 集成与插件架构**

一个 Java 应用框架，统一 CLI 与 Web 两种运行形态：无需 main() 方法，通过 bin/dispatcher 命令启动，提供 @Action 注解路由、内置 HTTP 服务器（Netty/Tomcat 集成）、最小化配置与插件式架构。README 描述其面向 AI 集成场景设计，脚手架可选生成 basic、web、mcp、workflow、agent 五类项目。运行要求 JDK 17+ 与 Maven，Apache 2.0 许可。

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

- CLI 与 Web 统一设计，同一代码库运行于两种模式
- 脚手架一条命令创建项目，可选 mcp/workflow/agent 模板
- 内置 HTTP 服务器，无需独立容器
- @Action 注解路由与最小化配置

## 适用场景

- 用 Java 构建 AI agent 或 MCP 相关应用
- 同一代码库同时提供 CLI 工具与 Web 服务
- 需要轻量框架替代传统 Java Web 开发流程

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L31: Or create a project with a single command (Linux/macOS, requires JDK 17+ and Maven; choose basic, web, mcp, workflo
> L119:  Unlike Spring Boot which is primarily web-centric, **tinystruct** treats CLI and Web as equal citizens. This make

## 星数曲线

```mermaid
xychart-beta
    title "tinystruct/tinystruct 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-25"]
    y-axis "stars" 364 --> 370
    line [365, 366, 367, 368, 369, 368, 368]
```

2026-11-26 365 → 2026-12-25 368（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `dad791754025` · [字段定义](../../DATASET.md)*
