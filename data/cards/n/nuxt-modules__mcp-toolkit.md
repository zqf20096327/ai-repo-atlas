# nuxt-modules/mcp-toolkit

⭐ 189 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nuxt-modules/mcp-toolkit) · [官网](https://mcp-toolkit.nuxt.dev) · 组织维护

**在 Nuxt 应用内零配置构建 MCP 服务器的模块**

一个 Nuxt 模块，用于在 Nuxt 应用内直接创建 Model Context Protocol (MCP) 服务器：以文件方式定义 tools、resources 与 prompts，自动发现并注册，无需配置。支持为每个 MCP 端点配置独立的定义与认证，内置 Nuxt DevTools 中的可视化 Inspector 调试工具，基于 Standard Schema 提供输入输出的类型校验。1.0 beta 依赖共享的 Nitro MCP 运行时，要求 Nuxt 4.6 及以上。另提供 Agent Skills 供 AI 编码助手安装使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 文件式定义 tools/resources/prompts，自动发现注册，零配置
- 独立端点：每个 MCP 服务器拥有自己的定义与认证
- Nuxt DevTools 内置 Inspector 可视化调试
- 提供 Agent Skills 辅助 AI 编码助手搭建与管理 MCP 服务器

## 适用场景

- 在 Nuxt 应用中为 AI 客户端暴露 tools 与 resources
- 为多个 MCP 服务器配置独立的定义和认证
- 借助 DevTools Inspector 调试 MCP 实现

## 场景标签

 · 领域:Web 开发/LLM 基础设施

## 证据(README 行号)

> L12: A Nuxt module to easily create a Model Context Protocol (MCP) server directly in your Nuxt application. Define MCP 
> L20: - 🚀 **Independent Endpoints** - Give each MCP server its own definitions and authentication

## 星数曲线

```mermaid
xychart-beta
    title "nuxt-modules/mcp-toolkit 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 181 --> 190
    line [182, 183, 184, 183, 184, 186, 187, 188, 189, 189]
```

2026-11-28 182 → 2026-12-27 189（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5f9becc7193d` · [字段定义](../../DATASET.md)*
