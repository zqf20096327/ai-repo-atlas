# glidermcp/glidermcp

⭐ 19 · MIT · 推送 2026-12-27 · [GitHub](https://github.com/glidermcp/glidermcp) · [官网](https://glidermcp.com) · 组织维护

**为编码 Agent 提供 C#/.NET 代码分析与重构的 MCP 工具集**

GliderMCP 仓库为一组面向编码 Agent 的本地 MCP 工具提供插件与支持资源：Glider 提供 C#/.NET 代码导航、诊断、分析与重构，另有 Keep（项目知识共享）、GliderTrace（命令执行与运行时证据）等产品，部分产品（TGlider/JGlider/Scout）已冻结不再发布。各产品作为服务器独立接入 MCP 客户端，仓库本身不含服务器实现，产品包有自己的许可条款与到期机制。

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

- 通过 MCP 协议向编码 Agent 提供 C#/.NET 代码导航、诊断、编辑与重构
- 提供 Claude Code 与 Codex 的插件及技能包
- 服务器本地处理代码，返回内容由 MCP 客户端控制
- 多个语言专用产品（TypeScript/Java/仓库搜索）与冻结状态说明

## 适用场景

- 让 AI 编码助手直接分析、编辑和重构 C#/.NET 项目
- 在 Claude Code 或 Codex 中安装本地代码分析工具集
- 为团队共享本地项目知识文档

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Local tools for coding agents. Start with **Glider** to navigate, analyze, edit, and refactor C#/.NET code through M
> L20: Each product connects independently to your MCP client. Choose its installation guide for requirements, connection 
> L86: This repository contains public support resources, plugins, and configuration templates. It does not contain the pr

## 星数曲线

```mermaid
xychart-beta
    title "glidermcp/glidermcp 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-22", "2026-12-29"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-30 18 → 2026-12-29 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `d71ed799e4e4` · [字段定义](../../DATASET.md)*
