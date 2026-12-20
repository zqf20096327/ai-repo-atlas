# tinystruct/tinystruct

⭐ 368 · Java · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/tinystruct/tinystruct) · [官网](https://tinystruct.org) · 组织维护

**Java Web/CLI 应用框架，支持 AI 集成与插件架构**

基于 Java 17+ 的轻量级模块化应用框架，统一支持 Web 与 CLI 两种运行模式：通过 bin/dispatcher 命令行直接启动应用，无需 main() 方法，内置 HTTP 服务器（可集成 Netty/Tomcat 生命周期），提供 @Action 注解路由与最小化配置。README 提到项目类型可选 basic、web、mcp、workflow 或 agent，定位为面向 AI 集成与插件式架构的开发框架；开发者用 Maven 引入依赖或通过 curl 脚本一键创建项目。性能测试展示约每秒 86,000 请求的处理能力。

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

- CLI 与 Web 统一设计，通过 dispatcher 命令启动应用无需 main()
- 内置轻量 HTTP 服务器，集成 Netty/Tomcat 生命周期
- @Action 注解路由与最小化配置，无 XML/YAML
- 提供 mcp/workflow/agent 等项目原型模板

## 适用场景

- 用 Java 快速搭建 Web 与 CLI 混合应用
- 创建含 MCP 或 agent 模板的 AI 相关 Java 项目
- 脚本自动化与轻量 HTTP 服务开发

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L31: Or create a project with a single command (Linux/macOS, requires JDK 17+ and Maven; choose basic, web, mcp, workflo
> L119:  Unlike Spring Boot which is primarily web-centric, **tinystruct** treats CLI and Web as equal citizens. This make

## 星数曲线

```mermaid
xychart-beta
    title "tinystruct/tinystruct 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-20"]
    y-axis "stars" 364 --> 370
    line [365, 366, 367, 368, 369, 368, 368]
```

2026-11-21 365 → 2026-12-20 368（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `66241de07f61` · [字段定义](../../DATASET.md)*
