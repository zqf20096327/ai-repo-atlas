# tinystruct/tinystruct

⭐ 368 · Java · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/tinystruct/tinystruct) · [官网](https://tinystruct.org) · 组织维护

**面向 AI 集成的轻量模块化 Java Web/CLI 应用框架**

tinystruct 是一个 Java 应用框架，支持 Web 与 CLI 双模式开发，描述中定位为面向 AI 集成与插件化架构。提供 archetype 模板与一键脚本创建项目（可选 basic、web、mcp、workflow、agent 类型），通过 Maven 引入依赖，无需 main() 方法即可用 bin/dispatcher 命令启动应用，内置 HTTP 服务器并支持基于 @Action 注解的路由。要求 JDK 17+ 与 Maven，Apache 2.0 许可。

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

- CLI 与 Web 统一设计，通过 bin/dispatcher 启动应用
- 一键脚本创建项目，模板含 basic/web/mcp/workflow/agent 类型
- 内置 HTTP 服务器，集成 Netty/Tomcat 生命周期
- 基于 @Action 注解的路由机制

## 适用场景

- 搭建 Java Web 与 CLI 应用
- 创建含 mcp 或 agent 模板的 AI 集成项目
- 以脚本方式运行 Java 任务自动化

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L29: You can follow this archetype to create a tinystruct-based project quickly: https://github.com/tinystruct/tinystruc
> L31: Or create a project with a single command (Linux/macOS, requires JDK 17+ and Maven; choose basic, web, mcp, workflo

## 星数曲线

```mermaid
xychart-beta
    title "tinystruct/tinystruct 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-24"]
    y-axis "stars" 364 --> 370
    line [365, 366, 367, 368, 369, 368, 368]
```

2026-11-25 365 → 2026-12-24 368（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `a693aeaf81a1` · [字段定义](../../DATASET.md)*
