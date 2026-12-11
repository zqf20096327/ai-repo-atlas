# tinystruct/tinystruct

⭐ 369 · Java · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/tinystruct/tinystruct) · [官网](https://tinystruct.org) · 组织维护 · 中文 README

**面向 AI 集成的模块化 Java 应用框架（Web 与 CLI）**

tinystruct 是一个用于 Java Web 与 CLI 开发的框架，描述中说明其面向 AI 集成与插件化架构。开发者通过 Maven 依赖引入，或用官方脚本创建基础、web、mcp、workflow、agent 等类型的项目骨架；可继承 AbstractApplication 编写应用，通过 bin/dispatcher 以 CLI 方式运行，也可启动内置 HTTP 服务。要求 JDK 17+ 与 Maven。架构特点包括无需 main() 方法、注解路由（@Action）、内置服务器生命周期管理与配置精简。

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

- 一键脚本创建 tinystruct 项目（可选 basic/web/mcp/workflow/agent 模板）
- CLI 与 Web 统一设计，通过 bin/dispatcher 运行应用
- 内置 HTTP 服务器生命周期（集成 Netty/Tomcat）
- @Action 注解路由，无需 main() 方法启动

## 适用场景

- 用 Java 快速搭建支持 AI 集成的 Web 或 CLI 应用
- 基于 mcp/agent 模板创建 agent 相关项目
- 开发插件化架构的 Java 应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L31: Or create a project with a single command (Linux/macOS, requires JDK 17+ and Maven; choose basic, web, mcp, workflo
> L119:  Unlike Spring Boot which is primarily web-centric, **tinystruct** treats CLI and Web as equal citizens. This make

## 星数曲线

```mermaid
xychart-beta
    title "tinystruct/tinystruct 星数(近 9 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-19", "2026-11-20", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 363 --> 370
    line [364, 365, 366, 365, 366, 367, 368, 369, 369]
```

2026-11-12 364 → 2026-12-11 369（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `f01fa5ed0f42` · [字段定义](../../DATASET.md)*
