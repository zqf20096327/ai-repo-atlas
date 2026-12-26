# glidermcp/glidermcp

⭐ 19 · MIT · 推送 2026-12-25 · [GitHub](https://github.com/glidermcp/glidermcp) · [官网](https://glidermcp.com) · 组织维护

**为编码 agent 提供本地代码分析的 MCP 工具集**

为 MCP 客户端（如 Claude Code、Codex CLI）提供本地代码分析工具的服务器插件集合：Glider 负责 C#/.NET 导航、诊断、分析与重构，TGlider 覆盖 TypeScript/JavaScript，另有只读 Java 预览、仓库搜索（已冻结）等独立产品。每个产品通过插件接入 MCP 客户端并提供技能文件；代码在本地处理，服务器实现不在本仓库内。非商业使用免费，商业使用当前免费，包带 90 天有效期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多产品线：C#/.NET、TS/JS、Java（只读预览）代码导航与分析
- 提供 Claude Code 与 Codex CLI 插件及配套 skill
- 代码本地处理，由 MCP 客户端控制返回内容流向
- 支持手动 MCP 连接与插件方式两种接入途径

## 适用场景

- 让编码 agent 导航、诊断和重构 C#/.NET 项目
- 在 Claude Code 中接入本地代码分析工具
- 让 agent 查询 Java 源码与编译器证据

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Local tools for coding agents. Start with **Glider** to navigate, analyze, edit, and refactor C#/.NET code through M
> L18: Each product connects independently to your MCP client. Choose its installation guide for requirements, connection 
> L83: This repository contains public support resources, plugins, and configuration templates. It does not contain the pr

## 星数曲线

```mermaid
xychart-beta
    title "glidermcp/glidermcp 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-22", "2026-12-26"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-27 18 → 2026-12-26 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `ea9ea44c94a5` · [字段定义](../../DATASET.md)*
