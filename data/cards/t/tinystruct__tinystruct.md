# tinystruct/tinystruct

⭐ 369 · Java · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/tinystruct/tinystruct) · [官网](https://tinystruct.org) · 组织维护 · 中文 README

**面向 Web 与 CLI 的轻量 Java 应用框架，支持 AI 集成**

tinystruct 是一个 Java 应用开发框架，统一 CLI 与 Web 两种运行方式：通过 bin/dispatcher 命令启动应用，无需编写 main() 方法；内置轻量 HTTP 服务器（集成 Netty/Tomcat 生命周期），提供基于 @Action 注解的路由机制。面向使用 Java 的开发者，可通过 archetype 或一键脚本创建基础、web、mcp、workflow、agent 等类型的项目。运行要求 JDK 17+ 与 Maven；框架以 Maven 依赖形式引入，也可打包为独立命令行 jar。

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

- CLI 与 Web 统一设计，通过 dispatcher 命令直接启动应用
- 内置轻量 HTTP 服务器，无需单独容器
- 基于 @Action 注解的路由机制
- 一键脚本可创建 basic/web/mcp/workflow/agent 类型项目

## 适用场景

- 用 Java 构建 CLI 与 Web 一体化的应用
- 创建基于 agent/mcp 模板的项目
- 以独立 jar 形式运行命令行工具

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L31: Or create a project with a single command (Linux/macOS, requires JDK 17+ and Maven; choose basic, web, mcp, workflo
> L119:  Unlike Spring Boot which is primarily web-centric, **tinystruct** treats CLI and Web as equal citizens. This make

## 星数曲线

```mermaid
xychart-beta
    title "tinystruct/tinystruct 星数(近 8 点)"
    x-axis ["2026-11-14", "2026-11-19", "2026-11-20", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13"]
    y-axis "stars" 364 --> 370
    line [365, 366, 365, 366, 367, 368, 369, 369]
```

2026-11-14 365 → 2026-12-13 369（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `556b654a215b` · [字段定义](../../DATASET.md)*
