# tinystruct/tinystruct

⭐ 369 · Java · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/tinystruct/tinystruct) · [官网](https://tinystruct.org) · 组织维护 · 中文 README

**Java 开发者的 AI 集成与插件化应用框架**

面向 Java 17+ 的模块化应用框架，支持 Web 与 CLI 双模式开发，内置 HTTP 服务器、注解路由（@Action）、无需 main() 方法的启动方式。通过 archetype 脚手架或一条 curl 脚本可快速创建 basic/web/mcp/workflow/agent 等类型的项目，定位为 AI 集成与插件化架构的开发底座。安装方式包括 Maven 依赖引入或打包为独立 jar 运行。框架本体是通用应用框架，AI 相关内容体现为面向 AI 集成的设计目标与 agent/mcp 项目模板。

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

- CLI 与 Web 统一设计，同一代码库支持两种运行形态
- 内置轻量 HTTP 服务器，无需外部容器
- @Action 注解路由，无 XML/YAML 配置
- archetype 一条命令创建 basic/web/mcp/workflow/agent 项目

## 适用场景

- 用 Java 构建同时支持命令行和 Web 的应用
- 搭建 AI agent 或 MCP 相关的 Java 项目
- 需要轻量级、少配置的 Java Web 服务框架

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L31: Or create a project with a single command (Linux/macOS, requires JDK 17+ and Maven; choose basic, web, mcp, workflo
> L119:  Unlike Spring Boot which is primarily web-centric, **tinystruct** treats CLI and Web as equal citizens. This make

## 星数曲线

```mermaid
xychart-beta
    title "tinystruct/tinystruct 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-17"]
    y-axis "stars" 364 --> 370
    line [365, 366, 365, 366, 367, 368, 369, 369]
```

2026-11-18 365 → 2026-12-17 369（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `a8b5f783da80` · [字段定义](../../DATASET.md)*
